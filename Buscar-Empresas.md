Para buscar y listar las empresas dadas de alta en CONTPAQi Contabilidad utilizamos la clase `TSdkListaEmpresas`.

# Buscar Todas Las Empresas

## Flujo De Trabajo
1. Posicionarse en el primer registro del catalogo de empresas utilizando la función `buscaPrimero()`
1. Si el valor retornado es `1` si existe un registro. Mapear las propiedades en una clase y agregarlo a un listado
1. Iterar sobre el resto del catalogo utilizando la función `buscaSiguiente`
1. Si el valor retornado es `1` si existe un registro. Mapear las propiedades en una clase y agregarlo a un listado
1. Seguir iterando hasta que el valor retornado sea `0`

## Ejemplos
El siguiente ejemplo tomado del repositorio [EmpresasRepository](https://github.com/AndresRamos/Contpaqi.Sdk.Contabilidad/blob/main/Examples/Contpaqi.Sdk.Contabilidad.Examples/Core.Application/Empresas/Servicios/EmpresasRepository.cs)
```csharp
public IEnumerable<EmpresaDto> BuscarTodasLasEmpresas()
{
    var empresas = new List<EmpresaDto>();

    var sdkResult = _sdkListaEmpresas.buscaPrimero();
    if (sdkResult == SdkResult.Success)
    {
        var empresa = _mapper.Map<TSdkListaEmpresas, EmpresaDto>(_sdkListaEmpresas);
        empresas.Add(empresa);
    }

    while (_sdkListaEmpresas.buscaSiguiente() == SdkResult.Success)
    {
        var empresa = _mapper.Map<TSdkListaEmpresas, EmpresaDto>(_sdkListaEmpresas);
        empresas.Add(empresa);
    }

    return empresas;
}
```

# Buscar Empresa Por Id

## Flujo De Trabajo
1. Buscar la empresa utilizando la funcion `buscaPorId(int id)`
1. Si el valor retornado es `1` si existe un registro. Mapear las propiedades en una clase

## Ejemplos
El siguiente ejemplo tomado del repositorio [EmpresasRepository](https://github.com/AndresRamos/Contpaqi.Sdk.Contabilidad/blob/main/Examples/Contpaqi.Sdk.Contabilidad.Examples/Core.Application/Empresas/Servicios/EmpresasRepository.cs)

```csharp
public EmpresaDto BuscarEmpresaPorId(int id)
{
    var sdkResult = _sdkListaEmpresas.buscaPorId(id);
    if (sdkResult == SdkResult.Success)
    {
        return _mapper.Map<TSdkListaEmpresas, EmpresaDto>(_sdkListaEmpresas);
    }

    return null;
}
```