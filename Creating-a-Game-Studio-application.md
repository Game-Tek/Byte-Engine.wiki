# Creating a Game Studio Application
To start using the Game Studio Engine in your application you will want to create an executable that links to our library. To have a valid instance that runs with the engine's default behaviour you will have to follow the steps detailed here to create your own engine application.

Here we won't show you the steps to create a new project inside your IDE, you might figure that out yourself.

## Steps
1. Create a new class, here we'll name it **"MyGEApplication"**. Include in your header, the file **"GameStudio.h"**. Then make your class inherit from `GS::Application`

`#include <GameStudio.h>`\
\
`class MyGEApplication : public GS::Application`\
`{`\
`};`

2. Declare a constructor and a destructor in your class.

`#include <GameStudio.h>`\
\
`class MyGEApplication : public GS::Application`\
`{`\
`MyGEApplication();`\
`~MyGEApplication();`\
`};`

3. In your class' `.cpp` file define the constructor and destructors.

`#include "MyGEApplication.h"`\

`MyGEApplication()`\
`{`\
`}`\
`~MyGEApplication()`\
`{`\
`}`

Here you may add any additional functionality that you want in your application.

4. Define an additional method in your class and name it `CreateApplication`, it should return a pointer to a new instance of your newly created class.

`GS::Application * GS::CreateApplication()`\
`{`\
`    return new MyGEApplication();`\
`}`

### **That's it!**

You've just created your own Game Studio application. Now when you start your executable all engine default functionality will run and startup your application for you.

Here's the complete code for this tutorial:

## Example

`.h` file:

`#include <GameStudio.h>`\
\
`class MyGEApplication : public GS::Application`\
`{`\
`MyGEApplication();`\
`~MyGEApplication();`\
`};`

`.cpp` file:

`#include "MyGEApplication.h"`

`MyGEApplication()`\
`{`\
`}`\

`~MyGEApplication()`\
`{`\
`}`\

`GS::Application * GS::CreateApplication()`\
`{`\
`return new MyGEApplication();`\
`}`