## SYNOPSIS
Throws an error if there is a bound parameter that exists in both the
mutually exclusive lists.

## SYNTAX

### MutuallyExclusiveParameters
```
Assert-BoundParameter -BoundParameterList <Hashtable> -MutuallyExclusiveList1 <String[]>
 -MutuallyExclusiveList2 <String[]> [-IfEqualParameterList <Hashtable>] 
 [<CommonParameters>]
```

### RequiredParameter
```
Assert-BoundParameter -BoundParameterList <Hashtable> -RequiredParameter <String[]>
 [-RequiredBehavior <BoundParameterBehavior>] [-IfParameterPresent <String[]>]
 [-IfEqualParameterList <Hashtable>] [<CommonParameters>]
```

### AtLeastOne
```
Assert-BoundParameter -BoundParameterList <Hashtable> [-IfEqualParameterList <Hashtable>]
 -AtLeastOneList <String[]> [<CommonParameters>]
```

## DESCRIPTION
This command asserts passed parameters.
It takes a hashtable, normally
`$PSBoundParameters`.
There are three parameter sets for this command.

>There is no built in logic to validate against parameters sets for DSC
>so this can be used instead to validate the parameters that were set in
>the configuration.

**MutuallyExclusiveParameters**

This parameter set takes two mutually exclusive lists of parameters.
If any of the parameters in the first list are specified, none of the
parameters in the second list can be specified.

**RequiredParameter**

Assert that required parameters has been specified, and throws an exception
if not.
Optionally it can be specified that parameters are only required
if a specific parameter has been passed.

**AtLeastOne**

Assert that at least one parameter from the specified list has been bound,
and throws an exception if none are present.

## EXAMPLES

### EXAMPLE 1
```
$assertBoundParameterParameters = @{
    BoundParameterList = $PSBoundParameters
    MutuallyExclusiveList1 = @(
        'Parameter1'
    )
    MutuallyExclusiveList2 = @(
        'Parameter2'
    )
}
Assert-BoundParameter @assertBoundParameterParameters
```

This example throws an exception if `$PSBoundParameters` contains both
the parameters `Parameter1` and `Parameter2`.

### EXAMPLE 2
```
Assert-BoundParameter -BoundParameterList $PSBoundParameters -RequiredParameter @('PBStartPortRange', 'PBEndPortRange')
```

Throws an exception if either of the two parameters are not specified.

### EXAMPLE 3
```
Assert-BoundParameter -BoundParameterList $PSBoundParameters -RequiredParameter @('Property2', 'Property3') -IfParameterPresent @('Property1')
```

Throws an exception if the parameter 'Property1' is specified and either
of the required parameters are not.

### EXAMPLE 4
```
Assert-BoundParameter -BoundParameterList $PSBoundParameters -RequiredParameter @('PBStartPortRange', 'PBEndPortRange') -RequiredBehavior 'Any'
```

Throws an exception if any of the two parameters are not present.

### EXAMPLE 5
```
Assert-BoundParameter -BoundParameterList $PSBoundParameters -RequiredParameter @('PBStartPortRange', 'PBEndPortRange') -RequiredBehavior 'All'
```

Throws an exception if all of the specified parameters are not present.

### EXAMPLE 6
```
Assert-BoundParameter -BoundParameterList $PSBoundParameters -AtLeastOneList @('Severity', 'MessageId')
```

Throws an exception if none of the parameters 'Severity' or 'MessageId' are specified.

### EXAMPLE 7
```
$assertBoundParameterParameters = @{
    BoundParameterList = $PSBoundParameters
    MutuallyExclusiveList1 = @(
        'Severity'
    )
    MutuallyExclusiveList2 = @(
        'MessageId'
    )
    IfEqualParameterList = @{
        Ensure = 'Present'
    }
}
Assert-BoundParameter @assertBoundParameterParameters
```

This example throws an exception if `$PSBoundParameters` contains both
the parameters `Severity` and `MessageId` and the parameter `Ensure` has
the value `Present`.

### EXAMPLE 8
```
Assert-BoundParameter -BoundParameterList $PSBoundParameters -RequiredParameter @('Property2', 'Property3') -IfEqualParameterList @{ Property1 = 'SpecificValue' }
```

Throws an exception if the parameter 'Property1' has the value 'SpecificValue'
and either of the required parameters are not specified.

### EXAMPLE 9
```
Assert-BoundParameter -BoundParameterList $PSBoundParameters -AtLeastOneList @('Severity', 'MessageId') -IfEqualParameterList @{ Ensure = 'Present' }
```

Throws an exception if the parameter 'Ensure' has the value 'Present' and
none of the parameters 'Severity' or 'MessageId' are specified.

## PARAMETERS

### -AtLeastOneList
An array of parameter names where at least one must be bound.

```yaml
Type: String[]
Parameter Sets: AtLeastOne
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -BoundParameterList
The parameters that should be evaluated against the mutually exclusive
lists MutuallyExclusiveList1 and MutuallyExclusiveList2.
This parameter is
normally set to the $PSBoundParameters variable.

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IfEqualParameterList
A hashtable of parameter names and their expected values.
The assertion will
only be performed if all the specified parameters in the BoundParameterList
have the exact values specified in this hashtable.

```yaml
Type: Hashtable
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IfParameterPresent
One or more parameter names that if specified will trigger the evaluation.
If neither of the parameter names has been specified the evaluation of required
parameters are not made.

```yaml
Type: String[]
Parameter Sets: RequiredParameter
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MutuallyExclusiveList1
An array of parameter names that are not allowed to be bound at the
same time as those in MutuallyExclusiveList2.

```yaml
Type: String[]
Parameter Sets: MutuallyExclusiveParameters
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MutuallyExclusiveList2
An array of parameter names that are not allowed to be bound at the
same time as those in MutuallyExclusiveList1.

```yaml
Type: String[]
Parameter Sets: MutuallyExclusiveParameters
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RequiredBehavior
Whether RequiredParameter requires all or at least one parameter to be present.

```yaml
Type: BoundParameterBehavior
Parameter Sets: RequiredParameter
Aliases:
Accepted values: All, Any

Required: False
Position: Named
Default value: All
Accept pipeline input: False
Accept wildcard characters: False
```

### -RequiredParameter
One or more parameter names that is required to have been specified.

```yaml
Type: String[]
Parameter Sets: RequiredParameter
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS




