Una vez que ya se ha agregado los paquetes en build.gradle de la app se pueden crear Actividades y Fragments que hereden de los elementos de Kripton, ejemplo:

````java
import com.gigigo.kbase.presentation.ui.KActivityBase;
import com.gigigo.kbase.presentation.ui.IFragmentListener;

import {su-paquete}.R;

public class RegisterActivity extends KActivityBase
        implements IFragmentListener {

    @Override
    protected int getLayoutResourceId() {
        return R.layout.activity_register;
    }

    @Override
    public void showError(Throwable exception) {

    }

    @Override
    public void showProgress(boolean active) {

    }

    @Override
    public void onFragmentActionComplete(Object data) {

    }
}
````

En este caso se hereda de la clase [KActivityBase](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kbase/presentation/ui/KActivityBase.html) y se utiliza la interfaz [IFragmentListener](https://kripton-documentation.firebaseapp.com/kripton_2.0/JavaDoc/com/gigigo/kbase/presentation/ui/IFragmentListener.html) en la cual se deben implementar los métodos:

* showError
* showProgress
* onFragmentActionComplete

Estos métodos al estar definidos en la interfaz es obligatoria su implementación aunque esté vacía. Los métodos de Kripton que se definieron como abstractos son opcionales, ej:

````java
    @Override
    protected void onInitialize() {
        super.onInitialize();
    }
````


