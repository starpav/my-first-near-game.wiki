## Features
- User login/logout through the [NEAR web wallet](https://wallet.near.org/).
- Calling view methods on smart contracts.
- Calling change methods on smart contracts.


***

**Let's go doing game!**


## Pre-requisites
Download this demo project https://godotengine.org/asset-library/asset/120
Clone or download this repository - https://github.com/svntax/godot-near-sdk
Download the C# Mono version of Godot 3.4. Copy the `addons/godot-near-sdk` directory into platformer project's `addons` directory.
Download templates https://downloads.tuxfamily.org/godotengine/3.4/mono/Godot_v3.4-stable_mono_export_templates.tpz 

Now when we start new project add `Near.gd` and `CryptoProxy.gd` as singletons through Godot's AutoLoad
![](https://github.com/starpav/my-first-near-game/blob/base/screenshots/Screenshot%20from%202021-12-03%2001-08-41.png)
Add new scenes "StartMenu" and "GameOverMenu" (best way duplicate "PauseMenu.tscn")
![](https://github.com/starpav/my-first-near-game/blob/base/screenshots/Screenshot%20from%202021-12-05%2021-19-55.png)
![](https://github.com/starpav/my-first-near-game/blob/base/screenshots/Screenshot%20from%202021-12-05%2021-23-49.png)
Rename your project like this
![](https://github.com/starpav/my-first-near-game/blob/base/screenshots/Screenshot%20from%202021-12-06%2020-18-05.png)
Close project with save changes.
Go to the project's folder, rename 2 files `.csproj` and `.sln`
![](https://github.com/starpav/my-first-near-game/blob/base/screenshots/Screenshot%20from%202021-12-06%2020-18-47.png)
Make sure that your `.csproj` file has the following elements in `<PropertyGroup>` and `<ItemGroup>`:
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
Open `.sln` file and edit the line that has the old project name
![](https://github.com/starpav/my-first-near-game/blob/base/screenshots/Screenshot%20from%202021-12-06%2020-19-16.png)

Open your project again and rebuild it.

> If you have not this files add a new C# script and delete them after (read more here https://docs.godotengine.org/en/stable/getting_started/scripting/c_sharp/c_sharp_basics.html#project-setup-and-workflow)
![](https://github.com/starpav/my-first-near-game/blob/base/screenshots/Screenshot%20from%202021-12-06%2020-19-45.png)


If you don't know how or if you have not enough time download base https://github.com/starpav/my-first-near-game/tree/base

## Get started!

Now we have a finished project. Let's connect to our smart contract.

1. Add script to scene "StartMenu":

```
extends Control

# Note: replace with the name of your deployed smart contract
const CONTRACT_NAME = "firstapp.aikotester.testnet"

onready var login_button = $ColorRect/SignInButton
onready var player_name_label = $ColorRect/PlayerNameLabel

var config = {
	"network_id": "testnet",
	"node_url": "https://rpc.testnet.near.org",
	"wallet_url": "https://wallet.testnet.near.org",
}
var wallet_connection
var balance_value = 0

func _ready():
	player_name_label.hide()
	$ColorRect/CenterContainer/VBoxContainer/StartButton.hide()
	$ColorRect/BalanceLabel.hide()
	$ColorRect/RefreshButton.hide()
	if Near.near_connection == null:
		Near.start_connection(config)
	
	wallet_connection = WalletConnection.new(Near.near_connection)
	wallet_connection.connect("user_signed_in", self, "_on_user_signed_in")
	wallet_connection.connect("user_signed_out", self, "_on_user_signed_out")
	if wallet_connection.is_signed_in():
		_on_user_signed_in(wallet_connection)
			

func _on_user_signed_in(wallet: WalletConnection):
	login_button.set_text("Sign Out")
	player_name_label.show()
	player_name_label.set_text(wallet.get_account_id())
	$ColorRect/CenterContainer/VBoxContainer/StartButton.show()
	$ColorRect/BalanceLabel.show()
	$ColorRect/RefreshButton.show()
	

func _on_user_signed_out(wallet: WalletConnection):
	login_button.set_text("Sign In")
	player_name_label.hide()
	$ColorRect/CenterContainer/VBoxContainer/StartButton.hide()
	$ColorRect/BalanceLabel.hide()
	$ColorRect/RefreshButton.hide()

func _on_StartButton_pressed():
	get_tree().change_scene("res://src/Main/Game.tscn")

func _on_ExitButton_pressed():
	get_tree().quit()

func _on_SignInButton_pressed():
	if wallet_connection.is_signed_in():
		wallet_connection.sign_out()
	else:
		wallet_connection.sign_in(CONTRACT_NAME)
```
