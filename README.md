# ⚙️ JNIDemo — Lab 22 : Développement Android avec JNI (Java Native Interface)

## Objectif

Construire une application Android capable de communiquer avec du code natif **C++** via **JNI**. L'application appelle plusieurs fonctions natives, envoie des paramètres Java vers C++, récupère des résultats calculés côté natif et gère le chargement de la bibliothèque partagée `.so`.

---

## Concepts Abordés

- **JNI** (Java Native Interface) — passerelle Java ↔ C++
- **NDK** (Native Development Kit) — outils de compilation native
- **CMake** — système de build pour la bibliothèque native
- Déclaration de méthodes `native` en Java
- Chargement de bibliothèque avec `System.loadLibrary()`
- Manipulation de types JNI : `jstring`, `jint`, `jintArray`
- Logs natifs avec `__android_log_print`
- Gestion des erreurs JNI (`UnsatisfiedLinkError`, overflow, null)

---

## Ce que l'Application Fait

**JNIDemo** réalise quatre démonstrations JNI :

| Fonction native        | Description                                      |
|-----------------------|--------------------------------------------------|
| `helloFromJNI()`      | Retourne une chaîne depuis C++                   |
| `factorial(int n)`    | Calcule le factoriel avec gestion d'overflow     |
| `reverseString(String s)` | Inverse une chaîne Java en C++              |
| `sumArray(int[] arr)` | Calcule la somme d'un tableau Java en C++        |

---

## Architecture du Flux JNI

```
MainActivity (Java)
      │
      │  appelle méthode native
      ▼
System.loadLibrary("native-lib")
      │
      ▼
libnative-lib.so (compilée par CMake/NDK)
      │
      ▼
native-lib.cpp (C++)
      │
      └── traitement natif → résultat renvoyé vers Java
```

---

## Structure du Projet

```
JNIDemo/
├── java/com/example/jnidemo/
│   └── MainActivity.java
├── cpp/
│   ├── CMakeLists.txt
│   └── native-lib.cpp
├── res/
│   └── layout/
│       └── activity_main.xml
└── build.gradle.kts
```

---

## Configuration CMake

```cmake
cmake_minimum_required(VERSION 3.22.1)
project("jnidemo")

add_library(native-lib SHARED native-lib.cpp)

find_library(log-lib log)

target_link_libraries(native-lib ${log-lib})
```

---

## Déclaration des Méthodes Natives (Java)

```java
public native String helloFromJNI();
public native int factorial(int n);
public native String reverseString(String s);
public native int sumArray(int[] values);

static {
    System.loadLibrary("native-lib");
}
```

---

## Implémentation C++ (native-lib.cpp)

### Hello World natif
```cpp
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_jnidemo_MainActivity_helloFromJNI(JNIEnv* env, jobject) {
    return env->NewStringUTF("Hello from C++ via JNI !");
}
```

### Factoriel avec gestion d'overflow
```cpp
extern "C" JNIEXPORT jint JNICALL
Java_com_example_jnidemo_MainActivity_factorial(JNIEnv* env, jobject, jint n) {
    if (n < 0) return -1;
    long long fact = 1;
    for (int i = 1; i <= n; i++) {
        fact *= i;
        if (fact > INT_MAX) return -2; // overflow
    }
    return static_cast<jint>(fact);
}
```

### Inversion de chaîne
```cpp
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_jnidemo_MainActivity_reverseString(JNIEnv* env, jobject, jstring javaString) {
    const char* chars = env->GetStringUTFChars(javaString, nullptr);
    std::string s(chars);
    env->ReleaseStringUTFChars(javaString, chars);
    std::reverse(s.begin(), s.end());
    return env->NewStringUTF(s.c_str());
}
```

### Somme d'un tableau
```cpp
extern "C" JNIEXPORT jint JNICALL
Java_com_example_jnidemo_MainActivity_sumArray(JNIEnv* env, jobject, jintArray array) {
    jsize len = env->GetArrayLength(array);
    jint* elements = env->GetIntArrayElements(array, nullptr);
    long long sum = 0;
    for (jsize i = 0; i < len; i++) sum += elements[i];
    env->ReleaseIntArrayElements(array, elements, 0);
    return static_cast<jint>(sum);
}
```

---

## Résultats Attendus

```
Hello from C++ via JNI !
Factoriel de 10 = 3628800
Texte inversé : !lufrewop si INJ
Somme du tableau = 150
```

---

## Logs Natifs (Logcat)

Filtrer par tag `JNI_DEMO` dans Logcat :
```
Appel de helloFromJNI depuis le natif
Factoriel de 10 calculé en natif = 3628800
String inversée = !lufrewop si INJ
Somme du tableau = 150
```

---

## Tests à Effectuer

| Test                    | Entrée              | Résultat attendu |
|------------------------|---------------------|-----------------|
| Valeur normale         | `factorial(10)`     | `3628800`       |
| Valeur négative        | `factorial(-5)`     | `-1`            |
| Dépassement            | `factorial(20)`     | `-2`            |
| Chaîne vide            | `reverseString("")` | `""`            |
| Tableau vide           | `sumArray({})`      | `0`             |

---

## Erreurs Fréquentes

### UnsatisfiedLinkError
- Nom de bibliothèque incorrect dans `loadLibrary`
- Signature JNI incorrecte (package ou classe modifié)
- La `.so` n'a pas été générée

### Règle de nommage JNI
```
Java_[package]_[Classe]_[méthode]
Java_com_example_jnidemo_MainActivity_helloFromJNI
```

---

## Quand Utiliser JNI

| Cas d'usage                    | Exemple                              |
|-------------------------------|--------------------------------------|
| Calcul intensif               | Traitement d'image, chiffrement      |
| Réutilisation bibliothèques   | OpenCV, moteurs audio/vidéo          |
| Protection logique sensible   | Algorithmes difficiles à reverse     |
| Interaction bas niveau        | API natives Android                  |

---

## Bonnes Pratiques

- ✅ Minimiser les allers-retours Java ↔ natif
- ✅ Libérer systématiquement les ressources JNI (`Release...`)
- ✅ Garder une API native propre et stable
- ✅ Utiliser les logs natifs uniquement en développement
- ✅ Vérifier la compatibilité ABI (arm64-v8a, x86_64)

---

## Prérequis

- Android Studio avec **NDK**, **CMake** et **LLDB** installés
- SDK Manager → SDK Tools → cocher NDK + CMake

---

## Comment Exécuter

1. Cloner ou ouvrir le projet dans **Android Studio**
2. Vérifier que NDK et CMake sont installés dans le SDK Manager
3. Lancer sur un émulateur ou appareil physique (Android 7.0+)
4. Observer les 4 résultats affichés à l'écran
5. Vérifier les logs natifs dans **Logcat** (filtre : `JNI_DEMO`)

---

## Référence du Lab

- **Numéro du lab :** 22
- **Titre :** Développement Android avec JNI (Java Native Interface)
- **Langage :** Java + C++
- **Min SDK :** 24 (Android 7.0 Nougat)
- **Build system :** CMake
- **Concepts clés :** JNI, NDK, native-lib.so, types JNI
