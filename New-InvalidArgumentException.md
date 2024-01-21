# New-InvalidArgumentException

## SYNOPSIS
Creates and throws an invalid argument exception.

## SYNTAX

```
New-InvalidArgumentException [-Message] <String> [-ArgumentName] <String> [<CommonParameters>]
```

## DESCRIPTION
Creates and throws an invalid argument exception.

## EXAMPLES

### EXAMPLE 1
```
New-InvalidArgumentException -ArgumentName 'Action' -Message 'My error message'
```

Creates and throws an invalid argument exception for (parameter) 'Action'
with the message 'My error message'.

## PARAMETERS

### -ArgumentName
The name of the invalid argument that is causing this error to be thrown.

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


