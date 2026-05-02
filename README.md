# LAB 7 — Analyse de Sécurité Mobile avec MobSF

## 1. Introduction

Ce rapport documente la mise en place d'un environnement d'analyse mobile et l'exploitation de **MobSF** (*Mobile Security Framework*) pour examiner une application Android intentionnellement conçue avec des failles de sécurité : **DIVA** (*Damn Insecure and Vulnerable Android App*).

L'ensemble du processus repose sur un émulateur Android dépourvu du Google Play Store, ce qui garantit un environnement d'exécution épuré, sans processus parasites susceptibles d'interférer avec l'analyse dynamique.

---

## 2. Objectifs

Les travaux réalisés dans ce lab couvrent les points suivants :

- Mise en place et vérification des prérequis logiciels.
- Configuration d'un émulateur Android dédié.
- Déploiement de MobSF via Docker.
- Chargement et inspection de l'APK DIVA.
- Conduite d'une analyse statique complète.
- Exécution de l'analyse dynamique.
- Supervision des événements d'exécution via Logcat.
- Validation du fonctionnement de Frida.
- Recensement des failles de sécurité identifiées.

---

## 3. Structure du projet

```
LAB7-MobSF-Dynamic-Analysis/
│
├── apk/
│   └── diva.apk
│
├── captures/
│   ├── 01_git_version.png
│   ├── 02_adb_version.png
│   ├── 03_docker_running.png
│   ├── 04_avd_without_playstore.png
│   ├── 05_mobsf_repository.png
│   ├── 06_adb_devices.png
│   ├── 07_docker_mobsf_running.png
│   ├── 08_mobsf_login.png
│   ├── 09_mobsf_dashboard.png
│   ├── 10_diva_apk_file.png
│   ├── 11_static_app_info.png
│   ├── 12_manifest_analysis.png
│   ├── 13_permissions.png
│   ├── 14_code_analysis.png
│   ├── 15_dynamic_analyzer_home.png
│   ├── 16_diva_available_dynamic_analysis.png
│   ├── 17_dynamic_analyzer_frida_running.png
│   ├── 18_dynamic_analyzer_connected_5556.png
│   ├── 19_dynamic_analysis_started_success.png
│   ├── 20_logcat_stream_diva_package_events.png
│   └── 21_diva_running_in_dynamic_analyzer.png
│
└── README.md
```

---

## 4. Stack technique

| Outil | Fonction |
|---|---|
| Git | Récupération des fichiers du projet MobSF |
| Android Studio | Création et gestion de l'émulateur Android |
| Android SDK Platform-Tools | Exécution des commandes `adb` |
| Docker Desktop | Conteneurisation et exécution de MobSF |
| MobSF | Moteur d'analyse statique et dynamique |
| DIVA APK | Application cible, volontairement vulnérable |

---

## 5. Vérification de l'environnement

### 5.1 Git

```powershell
git --version
```

![Git version](captures/01_git_version.png)

---

### 5.2 ADB (Android Debug Bridge)

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" version
```

![ADB version](captures/02_adb_version.png)

---

### 5.3 Docker

```powershell
docker --version
docker info
```

![Docker running](captures/03_docker_running.png)

---

## 6. Configuration de l'émulateur Android

Un AVD (*Android Virtual Device*) a été créé depuis Android Studio avec les paramètres suivants :

| Paramètre | Valeur retenue |
|---|---|
| Nom de l'AVD | `MobSF_DIVA_API_30` |
| Système Android | Android 11 |
| Niveau d'API | 30 |
| Image système | Google APIs |
| Architecture CPU | x86_64 |
| Google Play Store | Désactivé |

L'absence du Play Store limite les processus tournant en arrière-plan, ce qui réduit le bruit dans les logs et le trafic réseau capturé lors de l'analyse.

![AVD sans Play Store](captures/04_avd_without_playstore.png)

---

## 7. Déploiement de MobSF

MobSF a été cloné puis placé dans le répertoire suivant :

```
C:\Mobile-Security-Framework-MobSF
```

Ce dossier contient notamment le script de démarrage de l'émulateur :

```
scripts/start_avd.ps1
```

![MobSF repository](captures/05_mobsf_repository.png)

---

## 8. Démarrage de l'émulateur

Le démarrage de l'émulateur s'effectue via le script intégré à MobSF :

```powershell
cd C:\Mobile-Security-Framework-MobSF
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\scripts\start_avd.ps1 MobSF_DIVA_API_30
```

La commande `adb devices` confirme ensuite que l'émulateur est bien détecté :

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" devices
```

Résultat attendu :

```
emulator-5554   device
```

![ADB devices](captures/06_adb_devices.png)

---

## 9. Lancement de MobSF dans Docker

MobSF est démarré via la commande Docker suivante :

```powershell
docker run -it --rm -p 8000:8000 -e MOBSF_ANALYZER_IDENTIFIER=host.docker.internal:5556 opensecurity/mobile-security-framework-mobsf:latest
```

L'interface web est ensuite accessible à :

```
http://127.0.0.1:8000
```

![Docker MobSF running](captures/07_docker_mobsf_running.png)

---

## 10. Authentification sur MobSF

Les identifiants par défaut sont utilisés pour se connecter :

```
Identifiant : mobsf
Mot de passe : mobsf
```

![MobSF login](captures/08_mobsf_login.png)

Le tableau de bord s'affiche après authentification.

![MobSF dashboard](captures/09_mobsf_dashboard.png)

---

## 11. Préparation de l'APK DIVA

L'APK cible est placé dans le répertoire :

```
apk/diva.apk
```

![DIVA APK file](captures/10_diva_apk_file.png)

---

## 12. Analyse statique de DIVA

L'APK est soumis à MobSF via l'option **Upload & Analyze**. L'analyse statique produit un rapport couvrant les éléments suivants : métadonnées de l'application, permissions déclarées, contenu du Manifest, analyse du code source décompilé, certificats, composants exposés, secrets intégrés en dur et bibliothèques natives.

---

### 12.1 Métadonnées de l'application

| Élément | Valeur |
|---|---|
| Nom | Diva |
| Package | `jakhar.aseem.diva` |
| Activité principale | `jakhar.aseem.diva.MainActivity` |
| SDK cible | 23 |
| SDK minimal | 15 |
| Score de sécurité MobSF | 36/100 |

![Static App Info](captures/11_static_app_info.png)

---

### 12.2 Analyse du fichier Manifest

L'examen du Manifest révèle plusieurs configurations problématiques :

- le mode debug est activé dans l'application ;
- la sauvegarde ADB est autorisée (`android:allowBackup=true`) ;
- certaines activités restent accessibles sans protection ;
- un Content Provider est exporté ;
- des versions Android très anciennes sont prises en charge.

Ces points ouvrent différentes voies d'accès non autorisé aux données ou aux composants internes de l'application.

![Manifest Analysis](captures/12_manifest_analysis.png)

---

### 12.3 Permissions déclarées

| Permission | Niveau de risque | Implication |
|---|---|---|
| `android.permission.INTERNET` | Normal | Accès au réseau Internet |
| `android.permission.READ_EXTERNAL_STORAGE` | Dangereux | Lecture de fichiers sur le stockage externe |
| `android.permission.WRITE_EXTERNAL_STORAGE` | Dangereux | Création et modification de fichiers externes |

Les deux permissions de stockage sont particulièrement sensibles : les données stockées en dehors du répertoire privé de l'application peuvent être consultées par d'autres applications.

![Permissions](captures/13_permissions.png)

---

### 12.4 Résultats de l'analyse de code

L'analyse statique du code décompilé met en évidence plusieurs comportements risqués :

- écriture de données dans les journaux système ;
- construction de requêtes SQL par concaténation de chaînes ;
- création de fichiers temporaires non sécurisés ;
- présence du flag de debug dans la configuration ;
- accès en lecture et en écriture au stockage externe.

Ces comportements sont caractéristiques des vulnérabilités couvertes par DIVA dans un cadre pédagogique.

![Code Analysis](captures/14_code_analysis.png)

---

## 13. Analyse dynamique avec MobSF

L'analyse dynamique est lancée depuis l'onglet **Dynamic Analyzer** de MobSF. Elle permet d'observer l'application en cours d'exécution et offre les fonctionnalités suivantes :

- consultation des journaux d'exécution en temps réel ;
- capture du trafic réseau ;
- suivi des fichiers créés ou modifiés ;
- déclenchement et test des activités ;
- instrumentation par Frida ;
- test de la configuration TLS/SSL ;
- génération d'un rapport dynamique final.

---

### 13.1 Interface de l'analyseur dynamique

L'onglet Dynamic Analyzer propose des options d'analyse pour Android et iOS. L'analyse Android est utilisée dans ce lab.

![Dynamic Analyzer Home](captures/15_dynamic_analyzer_home.png)

---

### 13.2 DIVA disponible pour l'analyse dynamique

Suite à l'analyse statique, DIVA apparaît dans la liste des applications prêtes pour l'analyse dynamique.

| Élément | Valeur |
|---|---|
| Fichier | `diva.apk` |
| Package | `jakhar.aseem.diva` |
| Action disponible | Démarrer l'analyse dynamique |

![DIVA available dynamic analysis](captures/16_diva_available_dynamic_analysis.png)

---

## 14. Problème rencontré : communication Docker ↔ émulateur

Au premier lancement de l'analyse dynamique, MobSF n'a pas réussi à joindre l'émulateur Android.

**Cause identifiée :** le port ADB (`5555`) n'était joignable qu'en local sur Windows (`127.0.0.1:5555`). Le conteneur Docker tentait d'y accéder via `host.docker.internal:5555`, mais cette route n'était pas disponible.

**Solution appliquée :** redirection du port `5556` vers `5555` via le mécanisme `portproxy` de Windows.

Commandes exécutées en PowerShell en mode administrateur :

```powershell
# Redirection de port
netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=5556 connectaddress=127.0.0.1 connectport=5555

# Autorisation dans le pare-feu Windows
netsh advfirewall firewall add rule name="MobSF ADB 5556" dir=in action=allow protocol=TCP localport=5556
```

MobSF est ensuite relancé avec l'identifiant d'analyseur mis à jour :

```powershell
docker run -it --rm -p 8000:8000 -e MOBSF_ANALYZER_IDENTIFIER=host.docker.internal:5556 opensecurity/mobile-security-framework-mobsf:latest
```

Après cette correction, l'émulateur est détecté avec succès.

![Dynamic Analyzer connected 5556](captures/18_dynamic_analyzer_connected_5556.png)

---

## 15. Lancement de l'analyse dynamique

Une fois la connectivité rétablie, MobSF démarre l'analyse dynamique de DIVA. L'interface affiche les modules disponibles :

- **Logcat Stream** — journal d'exécution en direct ;
- **Activity Tester** — test des activités déclarées ;
- **Exported Activity Tester** — test des activités exportées ;
- **TLS/SSL Security Tester** — évaluation de la sécurité des connexions chiffrées ;
- **Generate Report** — production du rapport d'analyse dynamique.

Des scripts Frida préconfigurés sont également disponibles pour l'instrumentation.

![Dynamic Analysis Started](captures/19_dynamic_analysis_started_success.png)

---

## 16. Instrumentation avec Frida

MobSF embarque Frida, un framework d'instrumentation dynamique. Les scripts disponibles par défaut permettent notamment de :

- surveiller les appels aux API système ;
- contourner le certificate pinning ;
- désactiver les mécanismes de détection du root ;
- neutraliser les vérifications de débogueur ;
- intercepter les données du presse-papiers.

![Dynamic Analyzer Frida](captures/17_dynamic_analyzer_frida_running.png)

---

## 17. Exécution de DIVA dans l'émulateur

L'application DIVA est lancée dans l'émulateur. Son écran principal expose une liste de challenges de sécurité, parmi lesquels :

- Insecure Logging ;
- Hardcoding Issues ;
- Insecure Data Storage ;
- Input Validation Issues ;
- Access Control Issues.

![DIVA running](captures/21_diva_running_in_dynamic_analyzer.png)

---

## 18. Supervision via Logcat

Le module **Logcat Stream** diffuse en temps réel les journaux Android générés par l'émulateur. Les événements filtrés sur le package `jakhar.aseem.diva` rendent visible le cycle de vie de l'application : installation, changements d'état et activité à l'exécution.

![Logcat DIVA package events](captures/20_logcat_stream_diva_package_events.png)

---

## 19. Bilan des opérations

| Étape | Résultat |
|---|---|
| Git | Opérationnel |
| ADB | Opérationnel |
| Docker Desktop | Opérationnel |
| Émulateur Android (API 30) | Configuré sans Play Store |
| MobSF (Docker) | Déployé et accessible |
| Import de l'APK DIVA | Réussi |
| Analyse statique | Complète |
| Analyse dynamique | Lancée après correction réseau |
| Redirection de port (5556→5555) | Appliquée avec succès |
| Frida | Disponible et opérationnel |
| Logcat | Événements DIVA visibles |
| DIVA | Opérationnelle dans l'émulateur |

---

## 20. Inventaire des vulnérabilités

| Vulnérabilité | Description |
|---|---|
| Mode debug activé | Facilite l'attachement d'un débogueur externe |
| Certificat de debug | L'application n'est pas signée pour la production |
| `allowBackup=true` | Extraction possible des données via ADB |
| Stockage externe | Exposition de fichiers accessibles à d'autres apps |
| Fuites dans les logs | Données sensibles visibles dans Logcat |
| Requêtes SQL directes | Risque d'injection SQL |
| Composants non protégés | Activités ou providers accessibles sans restriction |
| Secret en clair dans le code | Credential exposé dans le code source |
| Bibliothèque native | Présence de `libdivajni.so` |

---

## 21. Difficultés rencontrées

Le principal obstacle a été l'échec initial de connexion entre MobSF (conteneur Docker) et l'émulateur Android.

| Élément | Détail |
|---|---|
| Message d'erreur | `Cannot Connect to host.docker.internal:5555` |
| Cause | Le port 5555 n'était accessible qu'en loopback sur Windows |
| Solution | `portproxy` Windows mappant le port 5556 (accessible depuis Docker) vers 5555 (local) |
| Résultat | Connexion établie, analyse dynamique démarrée avec succès |

---

## 22. Conclusion

Ce lab a permis de construire un pipeline complet d'analyse sécuritaire d'une application Android, depuis la configuration de l'environnement jusqu'à l'observation du comportement à l'exécution.

MobSF s'est révélé efficace pour combiner analyse statique et dynamique en une seule plateforme. L'analyse statique a mis en évidence plusieurs failles structurelles dans DIVA, tandis que l'analyse dynamique — appuyée par Frida et Logcat — a permis de valider leur présence lors de l'exécution réelle.

L'application DIVA remplit pleinement son rôle pédagogique en concentrant des vulnérabilités représentatives des erreurs courantes rencontrées dans les applications Android en production.

---

