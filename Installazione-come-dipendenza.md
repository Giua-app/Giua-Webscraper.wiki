Prima di tutto devi sapere che tipo di "build tool" stai usando, per poi applicare le istruzioni qui sotto a seconda del tuo caso

### Gradle
Aggiungi JitPack al tuo top-level `build.gradle`
```gradle
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```

Inserisci la dipendenza nel `build.gradle` module (subproject)
```gradle
dependencies {
    // Giua scraper
    implementation 'com.github.Giua-app:Giua-Webscraper:VERSION'
}
```

Sostituisci "VERSION" con il numero scritto qui (senza la v iniziale) ![](https://img.shields.io/github/v/release/Giua-app/Giua-Webscraper?color=success&include_prereleases&label=%E2%80%8B&logo=github)


### Maven
Aggiungi JitPack nel tuo build file
```maven
<repositories>
	<repository>
             <id>jitpack.io</id>
	     <url>https://jitpack.io</url>
	</repository>
</repositories>
```

Aggiungi lo scraper
```maven
<dependency>
    <groupId>com.github.Giua-app</groupId>
    <artifactId>Giua-Webscraper</artifactId>
    <version>VERSION</version>
</dependency>
```

Sostituisci "VERSION" con il numero scritto qui (senza la v iniziale) ![](https://img.shields.io/github/v/release/Giua-app/Giua-Webscraper?color=success&include_prereleases&label=%E2%80%8B&logo=github)

​