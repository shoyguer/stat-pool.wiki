### Basic Health System

```gdscript
# Create a health stat
var health = StatPool.new(0, 100, 80) # min=0, max=100, current=80


## Signal connection
func _ready() -> void:
    health.value_changed.connect(_on_health_changed)
    health.depleted.connect(_on_player_died)
    health.fully_restored.connect(_on_resurrected)


## Example for how to use this plugin
func examples() -> void:
    # Take damage
    health.decrease(25)  
    # Heal
    health.increase(10)
    # 0.65 (65%)
    print(health.get_percentage())


func _on_health_changed(old_value, new_value, increased):
    health_bar.value = health.get_percentage() * 100


func _on_player_died():
    print("Game Over!")


func _on_resurrected():
    print("Respawn player")
```

## Stamina System

```gdscript
var stamina = StatPool.new() # Default start: min=0, max=100, current=100
var running: bool = false


## Drain stamina while running
func _process(delta):
    if Input.is_action_pressed("run") and not stamina.is_depleted():
        running = true
        stamina.decrease(30 * delta)
    else:
        running = false
    
    if not running and not stamina.is_filled():
        stamina.increase(20 * delta)  # Regenerate
```

## Hunger System

```gdscript
var health := StatPool.new() # Default start: min=0, max=100, current=100
var hunger = StatPool.new(0, 100, 50) # min=0, max=100, current=50


## Signal connection
func _ready() -> void:
    hunger.depleted.connect(_on_starving)


## Eat food
func eat_apple():
    hunger.increase(25)


## Will die if is starving
func _on_starving(stat):
    health.deplete()
```