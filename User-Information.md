During the game it is possible to set information about your users that will then be annotated to all other events.

* gender
* Facebook ID
* birth year (age)

> :information_source:<br>
> These user values will persist cross session/game-launch.<br>
> Set them to null to reset.

<br>
Set gender.
``` c#
GameAnalytics.SetGender(EGAGender.Female);
```

Set birth year.
``` c#
GameAnalytics.SetBirthYear(1980);
```

Set Facebook ID.
``` c#
GameAnalytics.SetFacebookId("123456789012345");
```

<br>

Field        | Type     | Description | Example 
:------------| :------- | :------------- | :---------
gender       | string   | Gender of player. | EGAGender.Female,  EGAGender.Male
birthYear    | integer   | The year the player was born. | 1980
facebookId   | string   | Facebook Id of the player. | 123456789012345

<!--
<br>
> :information_source:  
> Read more about user information [here](www.gameanalytics.com)
-->
<br><br>
[**NEXT &nbsp;→**](Debugging)