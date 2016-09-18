The Config-File contains [settings](https://github.com/KingOfDog/Kopfrechen-Trainer/wiki/settings) for the exercise generator. These settings include:
* enabling or disabling of addition, subtraction, multiplication and division exercises
* defining of minimal and maximum value of each exercise type (addition, subtraction, etc.)
* allow or forbid negative results in subtraction exercises
* allow or forbid comma results in division exercises
* selection of the language

## Location of the file

Steps to find the file (Windows):

1. Press `Windows` and `E`
2. Go to your user's folder
3. If you ever started the application there should appear a folder named "Kopfrechen Trainer" (Mental Arithmetic Trainer)
4. Open this folder
5. You should see a "settings.txt". This is the config file

## Content

| Variable | Function | Default Value | Possible Values |
| -------- | -------- | ------------- | --------------- |
| add | Should the generator use addition exercises | true | [true, false](https://en.wikipedia.org/wiki/Boolean_data_type) |
| sub | Should the generator use subtraction exercises | true | true, false |
| mul | Should the generator use multiplication exercises| true | true, false |
| div | Should the generator use division exercises | true | true, false |
| addMin | Minimum value of addition exercises | 1 | [Integer](https://en.wikipedia.org/wiki/Integer_(computer_science)) |
| addMax | Maximum value of addition exercises | 1000 | Integer |
| subMin | Minimum value of subtraction exercises | 1 | Integer |
| subMax | Maximum value of subtraction exercises | 1000 | Integer |
| mulMin | Minimum value of multiplication exercises | 0 | Integer |
| mulMax | Maximum value of multiplication exercises | 25 | Integer |
| divMin | Minimum value of division exercises | 1 | Integer |
| divMax | Maximum value of division exercises | 25 | Integer |
| subNeg | Enable/disable negative results in subtraction exercises | true | true, false |
| divComma | Enable/disable comma results in division exercises | false | true, false |
| lang | Select your language | en_US | de_DE, fr_FR, en_US |

## Example
The default configuration file looks like this:
```
{
    "add": true,
    "sub": true,
    "mul": true,
    "div": true,
    "addMin": 1,
    "addMax": 1000,
    "subMin": 1,
    "subMax": 1000,
    "mulMin": 0,
    "mulMax": 25,
    "divMin": 1,
    "divMax": 25,
    "subNeg": true,
    "divComma": false,
    "lang": "de_DE"
}
```