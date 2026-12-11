# Windows .NET: Staff attendance check

Here is a Windows .NET project in C# that handles this case. Clocks staff in and out with a face check that cannot be faked with a photo.

Terminal captures, liveness runs, and the match decides whether the punch is recorded.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

Not production code. Review the thresholds before you ship anything.
