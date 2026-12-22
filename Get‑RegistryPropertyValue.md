## SYNOPSIS
Returns the value of the property specified in the Name parameter.

## SYNTAX

```
Get-RegistryPropertyValue [-Path] <String> [-Name] <String> [-AllowMissing]
 [<CommonParameters>]
```

## DESCRIPTION
Returns the value of the property specified in the Name parameter at the
location provided in the Path parameter.

## EXAMPLES

### EXAMPLE 1
```
Get-RegistryPropertyValue -Path 'HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\Instance Names\RS' -Name 'RS'
```

Returns the value of the property RS at the specified path.

### EXAMPLE 2
```
Get-RegistryPropertyValue -Path 'HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server\Instance Names\RS' -Name 'RS' -ErrorAction 'Stop'
```

Returns the value of the property RS at the specified path, and throws an
exception if either that path or the name does not exist.

### EXAMPLE 3
```
Get-RegistryPropertyValue -Path 'HKCU:\SOFTWARE\Microsoft\Wisp\Touch' -Name 'Friction' -ErrorAction 'SilentlyContinue'
```

Returns the value of the property Friction at the specified path, and
suppresses any errors that may occur if the path or the name does not exist.

### EXAMPLE 4
```
Get-RegistryPropertyValue -Path 'HKCU:\Software\Example' -Name 'Version' -AllowMissing -ErrorAction 'Stop'
```

Returns the version if it exists.
A missing key or value is allowed,
but an access failure stops the command.

## PARAMETERS

### -AllowMissing
Treats Path and Name as literal names.
Returns no value if the registry
key or named value does not exist.
Other errors follow the caller's
error action preference.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Name
Specifies the name of the property to return the value for.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Path
Specifies the path where to look for the specified property name.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None.
## OUTPUTS

### `System.Object`
### Returns the registry value in its stored type.
## NOTES
Without AllowMissing or an explicit ErrorAction, the command suppresses
non-terminating errors from Get-ItemProperty.

## RELATED LINKS




