Para buscar y listar las empresas dadas de alta en CONTPAQi Contabilidad utilizamos la clase `TSdkListaEmpresas`.

# Buscar Todas Las Empresas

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