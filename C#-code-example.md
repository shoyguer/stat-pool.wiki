## Health System

```csharp
using Godot;

public partial class HealthSystem : Node
{
    // Create a health stat
    private Resource health;
    private ProgressBar healthBar; // Assuming you have a health bar UI element
    
    public override void _Ready()
    {
        // Create StatPool with min=0, max=100, current=80
        health = ClassDB.Instantiate("StatPool").As<Resource>();
        health.Set("min_value", 0);
        health.Set("max_value", 100);
        health.Set("value", 80);
        
        // Signal connections
        health.Connect("value_changed", new Callable(this, nameof(OnHealthChanged)));
        health.Connect("depleted", new Callable(this, nameof(OnPlayerDied)));
        health.Connect("fully_restored", new Callable(this, nameof(OnResurrected)));
        
        Examples();
    }
    
    // Example for how to use this plugin
    private void Examples()
    {
        // Take damage
        health.Call("decrease", 25);
        // Heal
        health.Call("increase", 10);
        // 0.65 (65%)
        GD.Print(health.Call("get_percentage"));
    }
    
    private void OnHealthChanged(int oldValue, int newValue, bool increased)
    {
        if (healthBar != null)
            healthBar.Value = health.Call("get_percentage").AsSingle() * 100;
    }
    
    private void OnPlayerDied(Resource stat)
    {
        GD.Print("Game Over!");
    }
    
    private void OnResurrected(Resource stat)
    {
        GD.Print("Respawn player");
    }
}
```

## Stamina System

```csharp
using Godot;

public partial class StaminaSystem : Node
{
    private Resource stamina; // Default start: min=0, max=100, current=100
    private bool running = false;
    
    public override void _Ready()
    {
        // Create default StatPool (min=0, max=100, current=100)
        stamina = ClassDB.Instantiate("StatPool").As<Resource>();
    }
    
    // Drain stamina while running
    public override void _Process(double delta)
    {
        if (Input.IsActionPressed("run") && !stamina.Call("is_depleted").AsBool())
        {
            running = true;
            stamina.Call("decrease", 30 * delta);
        }
        else
        {
            running = false;
        }
        
        if (!running && !stamina.Call("is_filled").AsBool())
        {
            stamina.Call("increase", 20 * delta);  // Regenerate
        }
    }
}
```

## Hunger System

```csharp
using Godot;

public partial class HungerSystem : Node
{
    private Resource health; // Default start: min=0, max=100, current=100
    private Resource hunger; // min=0, max=100, current=50
    
    public override void _Ready()
    {
        // Create default health StatPool (min=0, max=100, current=100)
        health = ClassDB.Instantiate("StatPool").As<Resource>();
        
        // Create hunger StatPool with min=0, max=100, current=50
        hunger = ClassDB.Instantiate("StatPool").As<Resource>();
        hunger.Set("min_value", 0);
        hunger.Set("max_value", 100);
        hunger.Set("value", 50);
        
        // Signal connection
        hunger.Connect("depleted", new Callable(this, nameof(OnStarving)));
    }
    
    // Eat food
    public void EatApple()
    {
        hunger.Call("increase", 25);
    }
    
    // Will die if is starving
    private void OnStarving(Resource stat)
    {
        health.Call("deplete");
    }
}
```