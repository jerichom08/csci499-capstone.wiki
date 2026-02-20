# Project Architecture

## File Structure
```
/csci499-capstone
├─ assets/

├─ scenes/
│  ├─ player/
│  └─ enemies/

├─ scripts/
│  ├─ player/
│  └─ enemies/

├─ project.godot
├─ .godot/        # auto-generated (do not edit/commit)
├─ .editorconfig
└─ README.md
```

## Coding Standards

### General 
- Use GDScript (Godot 4 syntax) 
- One script per entity 
- Use clear naming 

### Variables 
- Use @export for tunable values 
- Avoid hardcoding values 

### Nodes 
- Avoid hardcoded node paths if possible 
- Prefer exported node references 

### Structure 
- Keep functions small and focused 
- Separate logic (movement, combat, etc.) 

### Naming 
- Classes: PascalCase 
- Variables/functions: snake_case/_func_name()