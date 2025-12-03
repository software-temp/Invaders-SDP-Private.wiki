## 1. **MVC Architecture**
+ **Overview**
  + Provides a clear separation of concerns between game logic(Model), rendering(View), and flow control(Controller)

+ **Purpose**
  + Establish consistent development rules
  + Prevent mixing rendering logic with game logic
  + Improve maintainability, reduces merge conflicts
  + Enable parallel team development

***

### **Refactoring View Layer**

**[Before]**
  + **DrawManager**: responsible for almost **all rendering operations** by itself  
  
**[After]**
  + **GameView**: Serve as Rendering Orchestrator for Game State
  + **DrawManager**: serve as Rendering Infrastructure Manager
  + **SpriteAtlas**: Manage all sprites of entities
  + **DTO package**: Transfer Model data to the View in a safe, structured form
    + HUDInfoDTO
    + ShopInfoDTO
  + **Renderer package**: Process actual rendering
    + EntityRenderer
    + UIRenderer
    + HUDRenderer
    + ItemRenderer
    + ShopRenderer
    + SpecialAnimationRenderer
  + **BackBuffer**
  + **FontPack**


## 2. GitHub Rules

## 3. Agile Process
