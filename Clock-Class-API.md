# Clock API
Game Studio provides a system to query different time related variables, such as the DeltaTime, running time, real hour, real day of the week, etc. Here we will show every method available and what they do.

## DataTypes
#### Time
`struct Time`\
Contains:
* `uint8` Hour;
* `uint8` Minute;
* `uint8` Second;

#### Days
`enum Days`\
Contains:
* Monday
* Tuesday
* Wednesdey
* Thursday
* Friday
* Saturday
* Sunday

#### Months
`enum Month`\
Contains:
* January
* February
* March
* April
* May
* June
* July
* August
* September
* October
* November
* December

## Methods
### Game Time
`float Clock::GetDeltaTime()`\
Returns the time difference in seconds since the last game update (tick).

`float Clock::GetGameDeltaTime()`\
Returns the DeltaTime but adjusted for time dilation. If you want your game to run at a different speed than real life you can set the time dilation.

`float Clock::GetElapsedTime()`\
Returns the elapsed real time since the application launched, can be thinked of as the sum of all past DeltaTimes.

`float Clock::GetElapsedGameTime()`\
Returns the elapsed game time since the application launched, can be thinked of as the sum of all past GameDeltaTimes.

### Real Time
`uint16 Clock::GetYear()`\
Returns the current local year of the computer.

`Months Clock::GetMonth()`\
Returns the current local month of the computer.

`uint8 Clock::GetDayOfMonth()`\
Returns the current local month of the computer.

`Days Clock::GetDayOfWeek()`\
Returns the current local day of the week.

`Time Clock::GetTime()`\
Returns the current local time of the computer.