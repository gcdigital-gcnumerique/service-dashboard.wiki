## Bar Volume chart

For Volumes by Department, Services, or Specific Service

`"name","Online","Telephone","InPerson","Mail"`

For example:

    "name","Online","Telephone","InPerson","Mail"
    "CIOB",2435434,23435,324123,1231254

For service specific outputs, the "name" fields are "Applications" and "Outputs"

For example:

     "name","Online","Telephone","InPerson","Mail"
     "Applications",123124,1231231,4324,123213
     "Outputs",12312,123434,354343,123123124

## For Completion Rate

     "name","completion"

`"name"` is of type string, and represents the name of the department

`"completion"`  is of type float and represents the percent completion. (ie. "30" is "30%")

example

     "name","completion"
     "CIOB",29

## For eEnabled Service Progress

     "name","eEnabled"

example:

       "name","eEnabled"
       "Registration",1

Expected values for `"eEnabled"` is are as follows

 1 = True

 0 = False

-1 = Not Applicable, this stage will be omitted from visualization and calculation.

Order matters.