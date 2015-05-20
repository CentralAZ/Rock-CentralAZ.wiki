# Steps

1. Create your EF Model under Rock.Model
2. Build Rock
3. Run the Rock.CodeGeneration program on the new entities.
3. This should have updated the RockContext.cs
4. Manually add the new classes to Visual Studio which will also add the references to the .csproj file.
5. When ready, commit your changes and push.
