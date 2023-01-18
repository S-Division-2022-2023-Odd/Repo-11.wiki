# Assign Weights to Objectives


<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Objectives | Weights
-- | --
Safety | 9
User friendly | 7
Portability | 6
Semiautomatic | 7

<!--EndFragment-->
</body>
</html>

# PUGH CHART For Concept Design Selection
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4
-- | -- | -- | -- | -- | --
Safety | 9 | ++ | - | DATUM | +
User friendly | 7 | + | -- | DATUM | 0
Portability | 6 | 0 | - | DATUM | 0
Semiautomatic | 7 | 0 | 0 | DATUM | 0
Score(+) |   | 25 | 0 | 0 | 9
Score(+) |   | 0 | 29 | 0 | 0
Total |   | 25 | -29 | 0 | 9

<!--EndFragment-->
</body>
</html>



# Selected Design

![image](https://user-images.githubusercontent.com/120158511/213206629-5dfbe248-2da6-4b51-b1c9-0802451e5a21.png)


# Funtion Clustering

![image](https://user-images.githubusercontent.com/120158511/213207013-a371f140-cc57-46e9-85d3-953ff9fb1e4c.png)



# Subsystem List
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

SL. No. | Subsystem
-- | --
1 | Initilization of control unit
2 | Data entering
3 | Processing

<!--EndFragment-->
</body>
</html>

# Interaction Details

## Initilization of control unit
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Interaction | Data entering | Processing
-- | -- | --
Spatial | yes | yes
Data | no | no
Material | no | yes

<!--EndFragment-->
</body>
</html>



# Data entering unit
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Interaction | Initilization of control unit | Processing unit
-- | -- | --
Spatial | yes | yes
Data | no | yes
Material | no | no

<!--EndFragment-->
</body>
</html>

# Processing unit
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Processing unit | Initilization of control unit | Data entering unit
-- | -- | --
Spatial | yes | yes
Data | no | yes
Material | yes | no

<!--EndFragment-->
</body>
</html>
