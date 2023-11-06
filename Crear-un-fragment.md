No hace falta añadir ninguna dependencia para tener acceso a los fragmentos del paquete androidX
pero si es recomendable añadir funciones extras sobre fragmentos a través de la siguiente
librería:

```
    val fragment_version = "1.6.2"
    implementation("androidx.fragment:fragment-ktx:$fragment_version")
```

Las clases de tipo Fragments que se creen deben extender de **Fragments()**.

```
    class ExampleFragment : Fragment(){
    
    }
```

En el layout del Activity, hay que añadir un **FragmentContainerView** e indicar:

- Un **id**.
- En el atributo **name** la clase del fragment a cargar. Una vez se inicie la actividad, se creará
  el fragmento.

Estas clases **no son registradas** en el fichero AndroidManifest.xml.

Para cargar cualquier otro fragmento en el FragmentContainerView debemos:

```
    fun changeFragment(fragment: Fragment) {
        supportFragmentManager.commit {
            replace(R.id.fragment_container, fragment)
            setReorderingAllowed(true)
            addToBackStack(null)
        }
    }
```

Donde el ``R.id.fragment_container`` el el FragmentContainerView y el ``fragment``es una instancia
del fragmento que queremos cargar. Este fragmento reemplazará al fragmento anterior.