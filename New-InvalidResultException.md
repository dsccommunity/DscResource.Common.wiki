# New-InvalidResultException

## SYNOPSIS
Creates and throws an invalid result exception.

## SYNTAX

```
New-InvalidResultException [-Message] <String> [[-ErrorRecord] <ErrorRecord>]
 [<CommonParameters>]
```

## DESCRIPTION
Creates and throws an invalid result exception.

## EXAMPLES

### EXAMPLE 1
```
$numberOfObjects = Get-ChildItem -Path $path
if ($numberOfObjects -eq 0)
{
    New-InvalidResultException -Message 'To few files'
}
```

Creates and throws an invalid result exception with the message 'To few files'

### EXAMPLE 2
```
try
{
    $numberOfObjects = Get-ChildItem -Path $path
}
catch
{
    New-InvalidResultException -Message 'Missing files' -ErrorRecord $_
}
```

Creates and throws an invalid result exception with the message 'Missing files'
and includes the exception that caused this terminating error.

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
## NOTES

## RELATED LINKS



