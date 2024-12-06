We use DocFX to document the internals of the Unity game frontend. Here are instructions to view our docs:

# Install DocFX
In powershell, run `dotnet tool update -g docfx`. Full installation instructions are [here](https://dotnet.github.io/docfx/). You only need to install DocFX.

# Start the server
Navigate to [/game/Documentation](https://github.com/jabbapen/Confectionary-Carnage/tree/main/game/Documentation), and run in your terminal:
`docfx docfx.json --serve`

You will see a link to localhost, where the docs are hosted.