## Features
- User login/logout through the [NEAR web wallet](https://wallet.near.org/).
- Calling view methods on smart contracts.
- Calling change methods on smart contracts.


***

**Let's go doing game!**

Download this demo project https://godotengine.org/asset-library/asset/120
Clone or download this repository - https://github.com/svntax/godot-near-sdk
Download the C# Mono version of Godot 3.4. Copy the `addons/godot-near-sdk` directory into platformer project's `addons` directory.
Download templates https://downloads.tuxfamily.org/godotengine/3.4/mono/Godot_v3.4-stable_mono_export_templates.tpz and 

Add `Near.gd` and `CryptoProxy.gd` as singletons through Godot's AutoLoad, and make sure that your `.csproj` file has the following elements in `<PropertyGroup>` and `<ItemGroup>`:
```xml
<PropertyGroup>
  <TargetFramework>net472</TargetFramework>
  <LangVersion>latest</LangVersion>
  <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
</PropertyGroup>
```
```xml
<ItemGroup>
  <PackageReference Include="Rebex.Elliptic.Ed25519" Version="1.2.1" />
  <PackageReference Include="SimpleBase" Version="2.1.0" />
</ItemGroup>
```

Edit platformer project if you know how worked Godot Engine. If you not know or if you have not enough time download base https://github.com/starpav/my-first-near-game/tree/base





