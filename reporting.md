# Reporting 

Allows the user to explore your data hierarchically: starting from a general vision of the project.

The user can consult each logical framework or data source, which contains indicators, which you can then disaggregate by collection site, parameter that you used to calculate them, and other disaggregations according to the data structure that you collected (age range, sex, pathologies, training content, ...).

# Display

In the Logframes > Indicator section :
- The symbol "!" appears in case of division by 0 (except if numerator is missing, see below)
- The symbol "?" will appear if the entire numerator (all the numerator's parameters) of a division is missing
- The symbol "?" will appear if the entire denominator of a divsion is missing
- The symbol "?" appears if any parameters values of a sum are missing
- The symbol "?" appears in periods yet to be inputted

In the Datasource section : 
- The symbol "?" appears if the data in question is missing (wether if some other data was inputted in the form or not) 
- if some data are missing in a input form, then the data appears in italic 

In all cases : 
- Agregations made over time (eg : summing months to compute trimestrial data) will appear in italic if at least one period is missing
- Agregations made over collection sites (eg : summing values from different sites) will appear in italic if the value from at least one site is missing
- When a symbol is displayed the background color of the cell is the default color (grey)

# Percentages in indicators on general report

In the indicator computation, it's possible to select default formulas that involve percentages calculations.

![percentage formula image](/img/monitool/percentage.png "Default percentage formula").

This type of formula require the general report to show the '%' or '‰' symbols as you can see in the picture.

![percentage values in the general report](/img/monitool/percentageReport.png "Percentage values in the general report").

The client required that you could also reach the same result using custom formulas. The code that checks the custom formulas is the following

```javascript
    if (/1000/.test(input.computation.formula)){
        this.unit = '‰';
    } else if (/100/.test(input.computation.formula)){
        this.unit = '%';
    }
```

Basically, because of this client requirement, all custom formulas that have 100 or 1000 as a factor will be treated as a percentage by the general report. This means that formulas like ```(A+B)/C*100``` can now be used to represent percentages correctly, but simpler formulas like ```100*A``` would be wrongly treated like percentages.