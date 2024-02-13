# New-NotImplementedException

## SYNOPSIS
Creates and throws or returns an not implemented exception.

## SYNTAX

```
New-NotImplementedException [-Message] <String> [[-ErrorRecord] <ErrorRecord>] [-PassThru]
 [<CommonParameters>]
```

## DESCRIPTION
Creates and throws or returns an not implemented exception.

## EXAMPLES

### EXAMPLE 1
```
if ($notImplementedFeature)
{
    New-NotImplementedException -Message 'This feature is not implemented yet'
}
```

Creates and throws an not implemented exception with the message 'This feature
is not implemented yet'.

### EXAMPLE 2
```
$errorRecord = New-NotImplementedException -Message 'This feature is not implemented yet' -PassThru
```

Creates and returns an not implemented exception with the message 'This feature
is not implemented yet'.

## PARAMETERS

### -ErrorRecord
The error record containing the exception that is causing this terminating error.

```yaml
Type: ErrorRecord
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Message
The message explaining why this error is being thrown.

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

### -PassThru
If specified, returns the error record instead of throwing it.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### None
### System.NotImplementedException
## NOTES

## RELATED LINKS



