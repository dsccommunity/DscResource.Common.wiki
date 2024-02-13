# New-ObjectNotFoundException

## SYNOPSIS
Creates and throws an object not found exception.

## SYNTAX

```
New-ObjectNotFoundException [-Message] <String> [[-ErrorRecord] <ErrorRecord>]
 [<CommonParameters>]
```

## DESCRIPTION
Creates and throws an object not found exception.

## EXAMPLES

### EXAMPLE 1
```
try
{
    Get-ChildItem -Path $path
}
catch
{
    New-ObjectNotFoundException -Message 'Could not get files' -ErrorRecord $_
}
```

Creates and throws an object not found exception with the message 'Could not
get files' and includes the exception that caused this terminating error.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### None
### None
## NOTES

## RELATED LINKS



