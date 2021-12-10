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
Download and install templates https://downloads.tuxfamily.org/godotengine/3.4/mono/Godot_v3.4-stable_mono_export_templates.tpz 

Now when we start new project add `Near.tscn` and `CryptoProxy.gd` as singletons through Godot's AutoLoad
![](https://github.com/starpav/my-first-near-game/blob/finish/GProjects/platformer/screenshots/Screenshot%20from%202021-12-08%2021-40-48.png)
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


If you don't know how or if you have not enough time download start version the game https://github.com/starpav/my-first-near-game/tree/start/GProjects/start_tutor

## Get started!

Now we have a finished offline game. Let's connect it to our smart contract.

1. Add script to scene "StartMenu". We have to create a new WalletConnection, set up functions for the user_signed_in and user_signed_out signals, and make sure the login button and username label have the correct text set if the user is already logged in.
![](https://github.com/starpav/my-first-near-game/blob/finish/GProjects/platformer/screenshots/Screenshot%20from%202021-12-07%2021-29-45.png)

```
extends Control

# Note: replace with the name of your deployed smart contract
const CONTRACT_NAME = "firstapp.YOUR_ACCOUNT.testnet"

onready var login_button = $ColorRect/SignInButton
onready var player_name_label = $ColorRect/PlayerNameLabel

var config = {
	"network_id": "testnet",
	"node_url": "https://rpc.testnet.near.org",
	"wallet_url": "https://wallet.testnet.near.org",
}
var wallet_connection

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

Now we needed add a new button and signal on pressed this button, that players can buy our tokens. Now it is first example how we can call change method.
![](https://github.com/starpav/my-first-near-game/blob/finish/GProjects/platformer/screenshots/Screenshot%20from%202021-12-08%2020-24-33.png)
```
func _on_BuyButton_pressed():
	if wallet_connection.is_signed_in():
		$ColorRect/ErrorLabel.hide()
		var args = {"account_id": wallet_connection.get_account_id()}
		wallet_connection.call_change_method(CONTRACT_NAME, "buy", args, \
		Near.DEFAULT_FUNCTION_CALL_GAS, 1)
```

After that I want to show players his balance in game. I add a new variable.

```
var balance_value = 0
```

and add signal on pressed button. It is example how we can call get method.

```
func _on_RefreshButton_pressed():
	if wallet_connection.is_signed_in():
		var args = {"account_id": wallet_connection.get_account_id()}
		var result = Near.call_view_method(CONTRACT_NAME, "ft_balance_of", args)
		if result is GDScriptFunctionState:
			result = yield(result, "completed")
		if result.has("error"):
			pass
		else:
			var data = result.data
			balance_value = int(data) / 100000000
			$ColorRect/BalanceLabel.set_text(str(balance_value))
			$ColorRect/ErrorLabel.hide()
```

Now we can start the game. I want add a price for each game. To do this, we use the send function of our smart contract. Change signal 
function on pressed start button.

```
func _on_StartButton_pressed():
	if wallet_connection.is_signed_in() and balance_value >= 10:
		var args = {"receiver_id": CONTRACT_NAME, \
		"amount": "1000000000"}
		wallet_connection.call_change_method(CONTRACT_NAME, "send", args, \
		Near.DEFAULT_FUNCTION_CALL_GAS) 
		get_tree().change_scene("res://src/Main/Game.tscn")
	else:
		$ColorRect/ErrorLabel.show()
```
> Final version `StartMenu.gd` here https://github.com/starpav/my-first-near-game/blob/finish/GProjects/platformer/src/UserInterface/StartMenu.gd

Ok. We can start the game, but can't earn money. Let's go fix this.
In `PauseMenu.gd` we must add WalletConnection.

```
const CONTRACT_NAME = "firstapp.YOUR_CONTRACT.testnet"

var wallet_connection

func _ready():
	wallet_connection = WalletConnection.new(Near.near_connection)
	hide()
```

and add call "ft_mint" function when game is over, smart contract minted tokens for amount collected coin in game.

```
func game_over(coin_value):
	if wallet_connection.is_signed_in():
		var args = {"receiver_id": wallet_connection.get_account_id(),\
					"amount": str(coin_value * 100000000)}
		wallet_connection.call_change_method(CONTRACT_NAME, "ft_mint", args)

func _on_QuitButton_pressed():
	var coins_value = $ColorRect/CoinsCounter.coins_collected
	game_over(coins_value)
	get_tree().paused = not get_tree().paused
	get_tree().change_scene("res://src/UserInterface/StartMenu.tscn")
	get_tree().set_input_as_handled()
```
> Final version `PauseMenu.gd` here https://github.com/starpav/my-first-near-game/blob/finish/GProjects/platformer/src/UserInterface/PauseMenu.gd

Now our game is complete. And we can test it. Export game in new folder.
![](https://github.com/starpav/my-first-near-game/blob/finish/GProjects/platformer/screenshots/Screenshot%20from%202021-12-07%2021-37-07.png)
![](https://github.com/starpav/my-first-near-game/blob/finish/GProjects/platformer/screenshots/Screenshot%20from%202021-12-08%2020-30-44.png)
Save it as `index.html` !!!
![](https://github.com/starpav/my-first-near-game/blob/finish/GProjects/platformer/screenshots/Screenshot%20from%202021-12-07%2021-37-18.png)

Go to this folder. Open terminal and start http server
```
python3 -m http.server
```
Open in browser localhost:8000

If you want download your game in github page. Create "new_repository"
```
git init
git add .
git commit -m "gh-pages"
git branch -M gh-pages
git remote add origin https://YOUR_ACCOUNT:YOUR_SSH_KEY@github.com/YOUR_ACCOUNT/new_repository.git
git push -u origin gh-pages
```
All done.
