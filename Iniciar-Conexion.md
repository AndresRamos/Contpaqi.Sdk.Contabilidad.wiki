El primer paso que debemos tomar cuando trabajamos con el SDK de CONTPAQi Contabilidad es el de establecer una conexión.

El flujo de trabajo cuando trabajamos con el SDK es el siguiente:
1. Iniciar conexión del SDK con el sistema de CONTPAQi Contabilidad
1. Iniciar session de usuario
1. Abrir empresa con la que vamos a trabajar
1. Realizar operaciones del SDK (generar catalogos, pólizas, ingreso/egresos...)
1. Cerrar la empresa
1. Terminar conexión del SDK

La clase del SDK con la que podemos realizar estas operación es `TSdkSesion`.

# Iniciar Conexión

```csharp
private readonly TSdkSesion _sdkSesion;

public void IniciarConexion()
{
    if (_sdkSesion.conexionActiva == 0)
    {
        _sdkSesion.iniciaConexion();
    }
}
```

En en ejemplo validamos si la conexión del SDK ya esta activa. Esto la hacemos consultando la propiedad `conexionActiva`. Si el valor es `0` la conexión no se ah iniciado por lo que mandamos a llamar la función `iniciaConexion()`.

# Iniciar Sesion De Usuario

```csharp
public void IniciarSesionUsuario()
{
    _sdkSesion.firmaUsuario();

    if (_sdkSesion.ingresoUsuario == 1)
    {
        SesionUsuarioIniciada = true;
    }
}

public void IniciarSesionUsuario(string nombreUsuario, string contrasena)
{
    _sdkSesion.firmaUsuarioParams(nombreUsuario, contrasena);

    if (_sdkSesion.ingresoUsuario == 1)
    {
        SesionUsuarioIniciada = true;
    }
}
```

El SDK nos proporciona las funciones para iniciar sesión de usuario: `firmaUsuario` y `firmaUsuarioParams`. La función `firmaUsuario` abre la ventana de inicio de sesión de Contabilidad y en esa ventana el usuario proporciona su nombre de usuario y contraseña. La función `firmaUsuarioParams` acepta el nombre de usuario y contraseña como parámetros. 
Las dos funciones no regresan ningún valor por lo que si queremos validar que la sesión de usuario fue iniciada exitosamente debemos hacerlo consultando la propiedad `ingresoUsuario `.

# Terminar Conexión

```csharp
 public void TerminarConexion()
{
    if (ConexionInciada)
    {
        _sdkSesion.finalizaConexion();
        ConexionInciada = false;
    }
}
```

Es muy importante que siempre terminemos la conexión del SDK para liberar todos los recursos utilizados por el SDK. De no hacerlos hay la posibilidad que el proceso y la conexión se queden abiertas y ocasione un error al querer volver a iniciar una conexión.