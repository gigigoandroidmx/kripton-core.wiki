Para utilizar la librería Kripton, se agrega en el archivo build.gradle del proyecto

````python
allprojects {
    repositories {

        maven { url 'https://jitpack.io' }
    }
}
````


Se agregan las dependencias en el Gradle de app

````python
dependencies {
    compile 'com.github.gigigoandroidmx.kripton-core:kmvp:{latest version}'
    compile 'com.github.gigigoandroidmx.kripton-core:kretrofitmanager:{latest version}'
    compile 'com.github.gigigoandroidmx.kripton-core:kbase:{latest version}'
}
````


