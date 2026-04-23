# SimonGame / FlashFocus

Modern ASP.NET Core Blazor implementation of the classic Simon electronic memory game. A cognitive skill training game designed to test and improve visual memory, reaction speed, pattern recognition and concentration.

---

## ✨ Features

### Game Modes
| Mode | Description |
|---|---|
| **Normal** | Single button memory challenge - one button flashes, player clicks the same button. Speed increases progressively over time. |
| **Medium** | Sequence memory challenge - increasing length button sequences, with reverse order twists every 3 rounds. |
| **Hard** | Advanced memory challenge mode. |

### Customization Options
- ✅ 3 difficulty grid sizes: **4x4 (16 buttons)**, **5x5 (25 buttons)**, **6x6 (36 buttons)**
- ✅ 2 color modes: Random rainbow colors / Monochrome single hue gradients (blue, green, purple, orange, turquoise)
- ✅ Progressive speed difficulty: Button highlight time reduces smoothly from 1000ms down to 50ms
- ✅ Bonus point system based on player response speed
- ✅ Persistent high score tracking per mode and grid size
- ✅ Game statistics logging (retains 120 last game records)
- ✅ Record breaking celebration animations
- ✅ Fully responsive user interface

---

## 🛠️ Technologies

| Component | Technology |
|---|---|
| Runtime | **.NET 8 SDK** |
| Framework | **ASP.NET Core Blazor Server** |
| UI Rendering | Blazor Interactive Server mode with real-time SignalR updates |
| Styling | **Bootstrap 5** + Blazor scoped CSS |
| State Management | Scoped per-user session state service |
| Dependencies | No external NuGet packages - uses only standard .NET SDK libraries |

---

## 🚀 Getting Started

### Prerequisites
- Install [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

### Run the application
```bash
# Navigate to project directory
cd SimonGame

# Run application
dotnet run
```

Application will launch on `https://localhost` (exact port is configured in `Properties/launchSettings.json`)

---

## 📂 Project Structure

```
SimonGame/
├── SimonGame.csproj              # Project file
├── Program.cs                    # Application entry point & service configuration
├── appsettings.json              # Application configuration
├── Components/
│   ├── App.razor                 # Root application component
│   ├── Routes.razor              # Routing configuration
│   ├── Layout/                   # Application layout & navigation
│   └── Pages/
│       ├── Home.razor            # Normal game mode (/)
│       ├── Medium.razor          # Medium game mode (/medium)
│       ├── Hard.razor            # Hard game mode (/hard)
│       └── Error.razor           # Error handling page
├── Services/
│   └── GameSessionState.cs       # Game state, high scores & statistics
└── wwwroot/                      # Static assets, styles & Bootstrap
```

---

## 🎮 Game Mechanics

- Game speed increases incrementally following carefully calibrated difficulty curve
- In Medium mode, every 3 rounds the sequence must be repeated in **reverse order**
- Response time is measured precisely for each click
- Bonus points awarded for fast reaction time
- High scores and game statistics are stored per user session
- All game logic runs on server with real-time UI updates via SignalR

---

## 📝 License

Standard MIT License

---
> This project was built with Blazor Server on .NET 8
