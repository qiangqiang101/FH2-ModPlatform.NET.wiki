# Page texts, the map and fast travel

Your text in the game's own pages, leaving the pause menu from a page of yours, a taken-over tile's icon, and the game's map and fast travel.

*New in 0.13.0. Page texts need FH2 Mod Platform 2.9.1 or later, the rest 2.9.3 or later.* On an older platform each does nothing and returns `false`. All are on `Mod`.

## Page texts

In the XAML of one of the game's pages (a UI file you replace with `SetFile`), `{Binding FH2Mod_Text_<name>}` shows a text of yours. Each page object that reads it asks for its own, so the name tag over each car can show something different.

```csharp
protected override void OnInit()
{
    AddPageText("MyMod_Tag", page => _tags.TryGetValue(page, out var t) ? t : "");
}

void TagsChanged() => PageTextChanged("MyMod_Tag");   // the pages read it again
```

| Member | What it does |
|---|---|
| `AddPageText(string name, Func<nint, string> get)` → `bool` | The text for `{Binding FH2Mod_Text_<name>}`: `get` gets the page object asking. `name` is 1 to 40 letters, digits or `_`, starting with your mod's name. From `OnInit`, before the game loads the page. `get` runs on the game's UI thread: keep it short. ⚠️ Not tested in the game yet. |
| `AddPageText(string name, Func<string> get)` → `bool` | The same, one text for every page. ⚠️ Not tested in the game yet. |
| `PageTextChanged(string name, nint page = 0)` | The text changed: that page (as `get` was given it), or every page for 0, reads it again at the game's next tick. Any thread. ⚠️ Not tested in the game yet. |

The game keeps every different text for the session, so keep to a small set: past 256 different texts for one name, the rest read as empty.

## Pages, the map and fast travel

| Member | What it does |
|---|---|
| `CloseMenus()` → `bool` | From a tile page's `ButtonPressed` (or a message box's choice over it): when it returns, the player leaves the pause menu altogether and is back driving, as the pause menu's own B does. ⚠️ Not tested in the game yet. |
| `SetPageTileIcon(string pageKey, string? icon)` → `bool` | The icon on the pause tile your page took over (`PageOptions.Tile`): a texture as the game's XAML names one, `"/ForzaUI;component/Textures/Anthem/Icons/PauseMenu/RoadTripProgress.png"`, the game's or one you gave with `SetFile`; null for the game's. It fills the tile without stretching, so a photo works too. From `OnInit`. ⚠️ Not tested in the game yet. |
| `OpenMap()` → `bool` | Opens the game's map, as its map button does while driving in free roam (within 5 s). Any thread. |
| `FastTravel(Vector3 at)` → `bool` | Your car to the road nearest `at`, with the game's own fast travel and its loading screen. Only while driving in free roam (it starts within 5 s). Any thread. `Player.TeleportTo` does it without the loading screen. |

On a page of your own design, `ButtonPressed` can now also get `PadButton.View` and `PadButton.Menu` (platform 2.9.3), and a page has up to 128 slots (it was 16). ⚠️ Not tested in the game yet.

## See also
- [Pop-ups, tips and message boxes](Pop-ups-tips-and-message-boxes): `MessageBoxOptions.NoBack` for a box with just "OK".
- [SettingsTile](SettingsTile)
