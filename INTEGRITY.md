# Document integrity / Integridad documental

The SHA256SUMS.txt file covers every file in this documentation revision except itself. It is not a manifest of software binaries. Verify against a trusted copy of the manifest; SHA-256 does not authenticate the publisher by itself. A future revision or signing step requires a new manifest for the actual bytes delivered.

SHA256SUMS.txt cubre todos los archivos de esta revisión documental excepto el propio manifiesto. No es un manifiesto de binarios del programa. Verifique contra una copia fiable del manifiesto; SHA-256 no autentica por sí mismo al editor. Una revisión o firma posterior requiere regenerar el manifiesto sobre los bytes efectivamente distribuidos.

From the repository root / Desde la raíz del repositorio:

Linux (GNU coreutils):
```sh
sha256sum -c SHA256SUMS.txt
```

Windows PowerShell:
```powershell
Get-Content -LiteralPath 'SHA256SUMS.txt' | ForEach-Object {
    $expected, $relative = $_ -split '  ', 2
    $actual = (Get-FileHash -LiteralPath $relative -Algorithm SHA256).Hash
    if ($actual -ne $expected) { throw "SHA-256 mismatch: $relative" }
    "OK: $relative"
}
```

The .gitattributes file disables automatic end-of-line conversion to preserve the distributed bytes. / El archivo .gitattributes evita la conversión automática de finales de línea para conservar los bytes distribuidos.
