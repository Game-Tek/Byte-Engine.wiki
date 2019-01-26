# Clock API
Game Studio provides a system to query different time related variables, such as the DeltaTime, running time, real hour, real day of the week, etc. Here we will show every method available and what they do.

## DataTypes
#### Time
`struct Time`\
Contains:
* `uint16` Hour;
* `uint16` Minute;
* `uint16` Second;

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
`Clock::GetDeltaTime()`\
Returns the time difference in seconds since the last game update (tick).

`Clock::GetGameDeltaTime()`\
Returns the DeltaTime but adjusted for time dilation. If you want your game to run at a different speed than real life you can set the time dilation.

`Clock::GetElapsedTime()`\
Returns the elapsed real time since the application launched, can be thinked of as the sum of all past DeltaTimes.

`Clock::GetElapsedGameTime()`\
Returns the elapsed game time since the application launched, can be thinked of as the sum of all past GameDeltaTimes.

### Real Time
`Clock::GetYear()`\
Returns the current local year of the computer.

`Clock::GetMonth()`\
Returns the current local month of the computer.

`Clock::GetDayOfMonth()`\
Returns the current local month of the computer.

`Clock::GetDayOfWeek()`\
Returns the current local day of the week.

`Clock::GetTime()`\
Returns the current local time of the computer.