# ...Provider.fs
`XmlProvider`, `JsonProvider`, `HtmlProvider`, `CsvProvider`

```f#
inherit DisposableTypeProviderForNamespaces(cfg, assemblyReplacementMap=[ "FSharp.Data.DesignTime", "FSharp.Data" ])

let asm = AssemblyResolver.init cfg (this :> TypeProviderForNamespaces)
let ns = "FSharp.Data"
let xmlProvTy = ProvidedTypeDefinition(asm, ns, "XmlProvider", None, hideObjectMethods=true, nonNullable=true)
let jsonProvTy = ProvidedTypeDefinition(asm, ns, "JsonProvider", None, hideObjectMethods=true, nonNullable=true)
let htmlProvTy = ProvidedTypeDefinition(asm, ns, "HtmlProvider", None, hideObjectMethods=true, nonNullable=true)
let csvProvTy = ProvidedTypeDefinition(asm, ns, "CsvProvider", None, hideObjectMethods=true, nonNullable = true)

let buildTypes (typeName:string) (args:obj[]) = 
    ...
    generateType (if schema <> "" then "XSD" else "XML") source getSpec this cfg encodingStr resolutionFolder resource typeName None
    generateType "JSON" source getSpec this cfg encodingStr resolutionFolder resource typeName (*maxNumberOfRows*)None
    generateType "HTML" (Sample sample) getSpec this cfg encodingStr resolutionFolder resource typeName (*maxNumberOfRows*)None
    generateType "CSV" (if sample <> "" then Sample sample else Schema schema) getSpec this cfg  encodingStr resolutionFolder resource typeName maxNumberOfRows




let parameters = [ProvidedStaticParameter("StaticBoolParam", typeof<bool>, parameterDefaultValue = false)]
let helpText = """<summary>...</summary><param name='Sample'>...</param>"""

do ...ProvTy.AddXmlDoc helpText
do ...ProvTy.DefineStaticParameters(parameters, buildTypes)
// Register the main type with F# compiler
do this.AddNamespace(ns, [ ...ProvTy ])

```