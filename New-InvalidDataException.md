# New-InvalidDataException

## SYNOPSIS
Creates and throws an invalid data exception.

## SYNTAX

```
New-InvalidDataException [-ErrorId] <String> [-Message] <String> 
 [<CommonParameters>]
```

## DESCRIPTION
Creates and throws an invalid data exception.

## EXAMPLES

### EXAMPLE 1
```
New-InvalidDataException -ErrorId 'InvalidDataError' -Message 'My error message'
```

Creates and throws an invalid data exception with the error id 'InvalidDataError'
and with the message 'My error message'.

## PARAMETERS

### -ErrorId
The error Id to assign to the exception.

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

### -Message
The error message to assign to the exception.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ErrorMessage

Required: True
Position: 2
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



