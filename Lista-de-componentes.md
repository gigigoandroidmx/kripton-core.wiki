### Funcionalidades

* **Arquitectura MVP**

Las clases de la librería Kripton están estructuradas y definidas para que el desarrollador que la utilice aplique una arquitectura **MVP**, en la cuál se utilicen Modelo, Vista, Presentación. En la Vista se definen todos los elementos visuales de la aplicación, en la capa de Presentación se define el control de los elementos de la Vista y es la interfaz de comunicación en el Modelo que es en donde se definen las reglas de negocio y la obtención de los datos ya sea por peticiones de red, de base de datos local, de archivos o de Shared Preferences.
***

* **Navegación**

La navegación se encuentra en dos clases, en la clase [KActivity](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/gigigo/com/kmvp/KActivity.html) se define la navegación por medio de un NavigationDrawer, que es el menú lateral nativo de Android. En la clase [KNavigationManager](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/gigigo/com/kmvp/KNavigationManager.html) se define el manejo de los fragments para la navegación.


***


* **Callback**

La clase [CallbackAdapter](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kbase/data/CallbackAdapter.html) declarada en el módulo kbase, maneja las respuestas de los servicios REST, tanto si son respuestas exitosas como si son respuestas con error.


***

* **Manejo de Listas por medio de Recycler**

Define la estructura y funcionalidad base para el manejo de listas con RecyclerView, esto por medio de las clases [KAdapter](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/gigigo/com/kmvp/KAdapter.html) y [KViewHolder](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/gigigo/com/kmvp/KViewHolder.html)


***

* **Retrofit Manager**

Es una extensión de Retrofit donde se agrega funcionalidad para mejorar el manejo de las peticiones y respuestas de red. También facilita la configuración y creación de peticiones de red por medio de Retrofit. Toda esta funcionalidad está definida en el módulo [kretrofitmanager](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kretrofitmanager/package-frame.html)
***

* **Branding**

Define la estructura y funcionalidad para el manejo de Temas y estilos dinámicos para aplicar branding en el proyecto. Esta parte está definido en el módulo **kbranding** que consta de los paquetes [kbranding](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kbranding/package-frame.html), [kbranding.adapter](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kbranding/adapter/package-frame.html) y [kbranding.binding](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kbranding/binding/package-frame.html)
***

* **Manejo de Permisos de Usuario**

Define la estructura y funcionalidad para el manejo de permisos de usuario, esto en el paquete [permissions](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kbranding/binding/package-frame.html)

***

* **Shared Preferences**

Define la funcionalidad para manipular información de Shared Preferences, se encuentra en el paquete [sharedpreferences](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kbase/presentation/utils/sharedpreferences/package-frame.html)
***

* **Widgets**

Se utiliza para el manejo de widgets, se encuentra en el paquete [widget](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kbase/presentation/widget/package-frame.html)
***