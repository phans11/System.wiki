First, add the "System"-Plugin to your BuildPatch.

 Go to your Main Class and paste following code to your onEnable() part:

>ConfigAPI config;
>
>@Override
>public void onEnable() {
>config = new ConfigAPI(String path, String fileName, Plugin plugin);
>}