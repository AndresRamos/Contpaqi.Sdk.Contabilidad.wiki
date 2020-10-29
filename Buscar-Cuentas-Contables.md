Para buscar y listar las cuentas contables dadas de alta en CONTPAQi Contabilidad utilizamos la clase `TSdkCuenta`.

# Buscar Todas Las Cuentas Contables

## Flujo De Trabajo
1. Posicionarse en el primer registro del catalogo de cuentas contables utilizando la función `consultaPorCodigo_buscaPrimero(ref int pValRet)` o `consultaPorNombre_buscaPrimero(ref int pValRet)`
1. Si el valor retornado es `1` si existe un registro. Mapear las propiedades en una clase y agregarlo a un listado
1. Iterar sobre el resto del catalogo utilizando la función `consultaPorCodigo_buscaSiguiente(ref int pValRet)` o `consultaPorNombre_buscaSiguiente(ref int pValRet)`
1. Si el valor retornado es `1` si existe un registro. Mapear las propiedades en una clase y agregarlo a un listado
1. Seguir iterando hasta que el valor retornado sea `0`

## Ejemplos
El siguiente ejemplo se tomo del repositorio [CuentaContableRepository](https://github.com/AndresRamos/Contpaqi.Sdk.Contabilidad/blob/main/Examples/Contpaqi.Sdk.Contabilidad.Examples/Core.Application/CuentasContables/Services/CuentaContableRepository.cs)
```csharp
public IEnumerable<CuentaContableDto> BuscarTodasPorCodigo()
{
    var cuentasList = new List<CuentaContableDto>();

    var sdkResult = 0;
    _sdkCuenta.consultaPorCodigo_buscaPrimero(ref sdkResult);
    if (sdkResult == SdkResult.Success)
    {
        var cuenta = _mapper.Map<TSdkCuenta, CuentaContableDto>(_sdkCuenta);
        cuentasList.Add(cuenta);
    }

    do
    {
        _sdkCuenta.consultaPorCodigo_buscaSiguiente(ref sdkResult);
        if (sdkResult == SdkResult.Success)
        {
            var cuenta = _mapper.Map<TSdkCuenta, CuentaContableDto>(_sdkCuenta);
            cuentasList.Add(cuenta);
        }
    } while (sdkResult == SdkResult.Success);

    return cuentasList;
}

public IEnumerable<CuentaContableDto> BuscarTodasPorNombre()
{
    var cuentasList = new List<CuentaContableDto>();

    var sdkResult = 0;
    _sdkCuenta.consultaPorNombre_buscaPrimero(ref sdkResult);
    if (sdkResult == SdkResult.Success)
    {
        var cuenta = _mapper.Map<TSdkCuenta, CuentaContableDto>(_sdkCuenta);
        cuentasList.Add(cuenta);
    }

    do
    {
        _sdkCuenta.consultaPorNombre_buscaSiguiente(ref sdkResult);
        if (sdkResult == SdkResult.Success)
        {
            var cuenta = _mapper.Map<TSdkCuenta, CuentaContableDto>(_sdkCuenta);
            cuentasList.Add(cuenta);
        }
    } while (sdkResult == SdkResult.Success);

    return cuentasList;
}
```