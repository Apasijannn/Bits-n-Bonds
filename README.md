<h1><img src="Docs/readme/banner.png" width="100%" alt="Bits &amp; Bonds: an open shipping box full of everyday objects on a green cutting mat"></h1>

<p align="center">
  <a href="https://zhan01.itch.io/bits-bonds"><img src="Docs/readme/play.png" width="340" alt="Play in your browser"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-6000.3.23f1-8a4a22" alt="Unity 6000.3.23f1">
  <img src="https://img.shields.io/badge/Gamevidia-Arkavidia_11.0-8a4a22" alt="Gamevidia, Arkavidia 11.0">
</p>

Bits & Bonds is a cozy experiment game about taking everyday things apart. A box lands on your workbench. Peel, cut, burn, blend or zap what's inside until it gives up the elements it's made of. There's no timer, no score and no way to lose.

<p><img src="Docs/readme/gameplay.gif" width="100%" alt="Gameplay: a banana is peeled, its peel is burnt with a blowtorch and blended into charcoal, and a Carbon card appears"></p>

## How a banana becomes carbon

<p><img src="Docs/readme/banana-to-carbon.png" width="100%" alt="Peel the banana by hand, burn the peel with the blowtorch, then blend it into charcoal powder to find carbon"></p>

Nobody tells you the recipe. Every object reacts to every tool in some way, and a hint shows up if you go 20 seconds without a discovery.

## Five tools

<p><img src="Docs/readme/tools.png" width="100%" alt="Hand: peel, open or pull things apart. Knife: cut things open. Blowtorch: burn, melt or boil. Blender: grind it into powder. Battery: split it with electricity."></p>

## Fill the board

<p><img src="Docs/readme/elements.png" width="100%" alt="Periodic table board with the 18 elements to find, from hydrogen to argon"></p>

<details>
<summary>Spoilers: how to find all 18</summary>

| Element | Start with | Then |
|---|---|---|
| C | Banana | Burn it, then blend it |
| H and O | Glass of ice | Melt the ice, then use the battery |
| Si | Glass of ice | Blend the empty glass, melt the powder, then use the battery |
| Na | Salt cube | Melt it, use the battery, then cut the granules |
| Cl | Salt cube | Melt it, then use the battery |
| S | Egg | Cook it, peel it, then burn it |
| P | Matchbox | Open it, cut the sleeve, then blend the striker strip |
| Mg | Sparkler | Light it |
| F | Toothpaste | Squeeze it out, dry it, melt it, then use the battery |
| Al | Soda can | Burn the paint off, cut it, then blend it |
| B | Laundry soap | Blend it, then heat it twice |
| Li | Disposable camera | Open it, then open its battery |
| Ne | Disposable camera | Open it, then use the battery on the light |
| Ar | Light bulb | Open it, then use the battery on the gas |
| He | Balloon | Pop it, then use the battery on the gas |
| N | Fertilizer | Open it, heat the granules, then heat the gas |
| Be | Emerald | Blend it, melt it, then use the battery |

</details>

## You can't get stuck

Every object is a line of data: what it is, and what each tool turns it into. This is the end of the emerald's path:

```csharp
D("serbuk_zamrud","Emerald powder",Kind.Serbuk,Form.Powder,"#6CC59A").On(Torch,Heat("lelehan_hijau"));
D("lelehan_hijau","Green melt",Kind.Cairan,Form.Liquid,"#56E39A")
    .On(Hand,R(Fx.Wobble)).On(Battery,Split("butiran_berilium",null));
D("butiran_berilium","Beryllium granules",Kind.Keras,Form.Solid,"#9AA3A8").Element("Be");
```

From those lines the game works out which elements each object can still become. Once nothing on the workbench leads to something new, it packs another box. Anything you've ruined but still need goes in first.

The tests use the same data. One checks that all 18 elements can be reached. Another is a bot that opens the first box and plays the real game until it has found them all.

Read the code: [CatalogItems.cs](Assets/Scripts/Game/CatalogItems.cs), [Catalog.cs](Assets/Scripts/Game/Catalog.cs) and [PackagePlaythroughTests.cs](Assets/Tests/PlayMode/PackagePlaythroughTests.cs).

## Made from scratch

- The 3D models are the team's own.
- A custom toon shader burns objects from the spot where the flame touches them.
- The music and most sound effects come from [Python scripts](Tools/generate_audio.py).

## Run it in Unity

```
git clone https://github.com/Apasijannn/Bits-n-Bonds.git
```

1. Open the folder with Unity `6000.3.23f1`.
2. Open `Assets/Scenes/MainMenu.unity` and press Play.
3. To run the tests, open **Window → General → Test Runner**.

The game was first called *Back to Atoms*, so you'll still see that name in the code and editor menus. To change recipes or make a build, see the [development guide](DEVELOPMENT.md).

## Team

| Who | Built |
|---|---|
| [Muhammad Dayyan Ghazanfar Latief](https://github.com/Apasijannn) | Game flow, element recipes, tutorial, automated tests |
| [RXhy](https://github.com/RXhy) | Tool mechanics, shaders, workbench and menu scenes |
| [JustDitz](https://github.com/JustDitz) | Audio, volume settings, tutorial polish |
| [Penelo-page](https://github.com/Penelo-page) | Main menu and interface design, element cards |

Made for the Gamevidia game jam at Arkavidia 11.0 in December 2026.

Fonts: Grandstander and Liberation Sans, both under the SIL Open Font License. Two interface sounds are from Pixabay: "Paper rustling page turn" by Makigai_MaiMai and "Tap" by u_y3wk5ympz8.

**Please don't try this at home.** The experiments are fictional and simplified for play.
