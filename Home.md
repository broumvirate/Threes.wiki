Welcome to the Threes wiki!

Imma tell you how to do this.

# To run the API:
You need the .NET 6 SDK. [You can get it right here.](https://dotnet.microsoft.com/en-us/download/dotnet/6.0). Download the SDK for whichever platform you have, Mac or Winnydows. You'll prolly need the x64 installer, make sure you get the SDK and not the runtime. (The SDK comes with all the runtimes you need)

Once you have the dotnet sdk, clone the repo on your machine. Enter `dotnet dev-certs https --trust` in your console the first time you install the sdk. This should only need to be done once. Click yes on whatever things it does.

Download the latest appsecrets.json from the discord server and put it in the ThreesApi folder. This isn't included in the git repo for obvious reasons, we've all made the mistake of committing the discord token before. Don't be that guy. It's in the gitignore so it should be pretty difficult to commit tokenry.

Navigate to the ThreesApi folder, and type `dotnet run` in the console. Pretty sure that'll do it for ya. Once it's running, go to `https://localhost:7203/api/Broumvirate` to see if you see the guys there. You can also visit `https://localhost:7203/swagger/index.html` to see all the auto-generated swagger API docs.

For editing, you can use Visual Studio (not Code), which is free on Mac and Windows but is pretty different between platforms. I personally use Jetbrains Rider, but it costo money (I get it for free 'cuz mass effect modding). You can also install the Omnisharp plugin in your VS Code and do it there. I tried it once and it kinda sucked but ymmv. Google the right plugins to install if you wanna C# it up in VS Code.

# To run the Frontend
You're gonna need node. I bet you already have that, but if not, figure out how to get NodeJS.

With the repo cloned, go to the ThreesFrontend subfolder. Run `npm install` in your console, and then `npm start` to start the server. You'll probably need the ThreesApi running in a separate console window. It should open the website at `https://localhost:3000/` on your compooper.

For editing, VSCode has pretty choggers javascript and react support.