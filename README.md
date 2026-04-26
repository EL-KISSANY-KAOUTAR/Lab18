# FireStorm CTF Challenge — WriteUp Complet

**Niveau :** Medium  
**Techniques :** Reverse Android (JADX), Hooking Java (Frida), Authentification Firebase  
**Objectif :** Forcer l'exécution d'une fonction cachée pour obtenir un mot de passe Firebase, puis récupérer le FLAG.

---

##  Vue d'ensemble

```
APK FireStorm
     │
     ▼
JADX ──► Trouve la méthode Password() cachée + credentials Firebase
     │
     ▼
Frida ──► Force l'exécution de Password() ──► Obtient le mot de passe
     │
     ▼
Firebase Auth ──► Connexion avec email + mot de passe
     │
     ▼
Realtime Database ──► Lecture du FLAG 🏁
```

---

##  Outils nécessaires

| Outil | Rôle | Installation |
|-------|------|-------------|
| Android Studio | Émulateur Android | https://developer.android.com/studio |
| ADB | Communication PC ↔ Émulateur | Inclus avec Android Studio |
| JADX-GUI | Décompiler l'APK | https://github.com/skylot/jadx/releases |
| Frida | Hooking dynamique | `pip install frida-tools` |
| Python + pyrebase4 | Authentification Firebase | `pip install pyrebase4` |

---

## ⚙️ Étape 1 : Préparation de l'environnement

### 1.1 Configurer ADB
ADB est installé avec Android Studio mais n'est pas dans le PATH par défaut.

```powershell
# Vérifier qu'ADB existe
dir "C:\Users\HP\AppData\Local\Android\Sdk\platform-tools\adb.exe"

# Créer un alias dans PowerShell
Set-Alias adb "C:\Users\HP\AppData\Local\Android\Sdk\platform-tools\adb.exe"
```

### 1.2 Lancer l'émulateur
- Ouvrir Android Studio
- Device Manager → Play ▶ sur l'émulateur
- Choisir un émulateur **sans Google Play** (Google APIs) — il est rooté par défaut

### 1.3 Installer l'APK
```powershell
adb install C:\Users\HP\Downloads\FireStorm.apk

# Vérifier l'installation
adb shell pm list packages | findstr fire
# Résultat : package:com.pwnsec.firestorm
```

### 1.4 Installer Frida
```powershell
pip install frida-tools
frida --version
# Résultat : 17.9.1
```

### 1.5 Installer frida-server sur l'émulateur
```powershell
# Vérifier l'architecture
adb shell getprop ro.product.cpu.abi
# Résultat : x86_64

# Télécharger frida-server-17.9.1-android-x86_64 depuis :
# https://github.com/frida/frida/releases/tag/17.9.1

# Pousser sur l'émulateur
adb push C:\Users\HP\Desktop\frida-server-17.9.1-android-x86_64 /data/local/tmp/frida-server

# Donner les permissions d'exécution
adb shell chmod +x /data/local/tmp/frida-server

# Lancer en arrière-plan
adb shell "/data/local/tmp/frida-server &"

# Vérifier
frida-ps -U
```

---

## Étape 2 : Analyse statique avec JADX

### 2.1 Ouvrir l'APK
1. Télécharger JADX-GUI depuis https://github.com/skylot/jadx/releases
2. Lancer `jadx-gui.exe`
3. File → Open files → Sélectionner `FireStorm.apk`

### 2.2 Trouver la méthode cachée
Dans le panneau gauche :
```
Sources → com → pwnsec → firestorm → MainActivity
```

La méthode `Password()` est présente mais **jamais appelée** :

```java
public String Password() {
    StringBuilder sb = new StringBuilder();
    String string  = getString(R.string.Friday_Night);
    String string2 = getString(R.string.Author);
    String string3 = getString(R.string.JustRandomString);
    String string4 = getString(R.string.URL);
    String string5 = getString(R.string.IDKMaybethepasswordpassowrd);
    String string6 = getString(R.string.Token);

    sb.append(string.substring(5, 9));    // "iday"
    sb.append(string4.substring(1, 6));   // "ttps:"
    sb.append(string2.substring(2, 6));   // "7575"
    sb.append(string5.substring(5, 8));   // "f.5"
    sb.append(string3);                   // "or_is_it_random???"
    sb.append(string6.substring(18, 26)); // partie du Token

    return generateRandomString(String.valueOf(sb)); // fonction native
}

public native String generateRandomString(String str); // dans libfirestorm.so
```

>  La fonction `generateRandomString` est native (dans `libfirestorm.so`),
> donc on ne peut pas calculer le mot de passe manuellement.
> C'est pour ça qu'on utilise Frida !

### 2.3 Récupérer les credentials dans strings.xml
Dans le panneau gauche :
```
Resources → res → values → strings.xml
```

```xml
<string name="firebase_email">TK757567@pwnsec.xyz</string>
<string name="google_api_key">AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY</string>
<string name="firebase_database_url">https://firestorm-9d3db-default-rtdb.firebaseio.com</string>
```

---

## 🪝 Étape 3 : Hooking avec Frida

### 3.1 Créer le script frida_firestorm.js
```javascript
Java.perform(function() {

    function getPassword() {
        console.log("[*] Début de la recherche d'instances de MainActivity...");

        Java.choose('com.pwnsec.firestorm.MainActivity', {

            onMatch: function(instance) {
                console.log("[+] MainActivity instance trouvée : " + instance);

                try {
                    var pass = instance.Password();
                    console.log("[+] Mot de passe Firebase généré : " + pass);
                } catch (e) {
                    console.log("[-] Erreur lors de l'appel de Password() : " + e);
                }
            },

            onComplete: function() {
                console.log("[*] Recherche des instances terminée.");
            }
        });
    }

    console.log("[*] Script chargé. Attente de 3 secondes avant exécution...");
    setTimeout(getPassword, 3000);
});
```

### 3.2 Lancer le script

```powershell
# Étape 1 : Passer ADB en root
adb root

# Étape 2 : Relancer frida-server
adb shell "pkill frida-server"
adb shell "/data/local/tmp/frida-server &"

# Étape 3 : Lancer l'app
adb shell am start -n com.pwnsec.firestorm/.MainActivity

# Étape 4 : Trouver le PID
frida-ps -U | findstr -i firestorm

# Étape 5 : Attacher Frida (remplace PID par le numéro trouvé)
frida -U -p PID -l C:\Users\HP\Desktop\frida_firestorm.js
```

### 3.3 Résultat attendu
```
[*] Script chargé. Attente de 3 secondes avant exécution...
[*] Début de la recherche d'instances de MainActivity...
[+] MainActivity instance trouvée : com.pwnsec.firestorm.MainActivity@10beabd
[+] Mot de passe Firebase généré : C7_dotpsC7t7f_._In_i.IdttpaofoaIIdIdnndIfC
[*] Recherche des instances terminée.
```

> Le mot de passe **change à chaque lancement** de l'app car la fonction native
> `generateRandomString` génère une partie aléatoire.

---

##  Étape 4 : Credentials Firebase

| Élément | Valeur |
|---------|--------|
| Email | `TK757567@pwnsec.xyz` |
| Mot de passe | *(obtenu via Frida à chaque fois)* |
| API Key | `AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY` |
| Database URL | `https://firestorm-9d3db-default-rtdb.firebaseio.com` |
| Auth Domain | `firestorm-9d3db.firebaseapp.com` |
| Project ID | `firestorm-9d3db` |

---

## Étape 5 : Récupérer le FLAG avec Python

### 5.1 Installer pyrebase4
```powershell
pip install pyrebase4
```

### 5.2 Créer get_flag.py
```python
import pyrebase

config = {
    "apiKey": "AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY",
    "authDomain": "firestorm-9d3db.firebaseapp.com",
    "databaseURL": "https://firestorm-9d3db-default-rtdb.firebaseio.com",
    "storageBucket": "firestorm-9d3db.appspot.com",
    "projectId": "firestorm-9d3db"
}

firebase = pyrebase.initialize_app(config)
auth = firebase.auth()

email = "TK757567@pwnsec.xyz"
password = "C7_dotpsC7t7f_._In_i.IdttpaofoaIIdIdnndIfC"  # Mot de passe obtenu via Frida

user = auth.sign_in_with_email_and_password(email, password)
print("Connexion reussie. Token obtenu.")

db = firebase.database()
flag_data = db.get(user['idToken'])
print("FLAG recupere :")
print(flag_data.val())
```

### 5.3 Exécuter
```powershell
python C:\Users\HP\Desktop\get_flag.py
```

### 5.4 Résultat attendu
```
Connexion reussie. Token obtenu.
FLAG recupere :
FLAG{...}
```

---

## Concepts clés appris

| Concept | Explication |
|---------|-------------|
| **Reverse Android** | Décompiler un APK avec JADX pour lire le code Java |
| **Dead Code** | Code présent mais jamais exécuté dans le flux normal |
| **Frida Hooking** | Intercepter et forcer l'exécution de méthodes Java à runtime |
| **Fonction Native** | Code C/C++ dans un `.so` appelé depuis Java via JNI |
| **Firebase Auth** | Authentification avec email/password via l'API REST Firebase |
| **Realtime Database** | Base de données Firebase accessible après authentification |


---
Le fichier PDF contient les explications ainsi que les images.
---
