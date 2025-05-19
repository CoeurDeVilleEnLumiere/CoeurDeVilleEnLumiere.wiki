# Folders organisation

Content/  
│  
├── Art/              
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── Textures/    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── Meshes/    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── Materials/    
├── Audio/           
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── SoundEffects/    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── Musics/    
├── Blueprints/       
├── UI/               
├── Input/               
├── Core/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Core systems (GameMode, GameInstance...)  
├── Maps/             
├── FX/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Particles, VFX systems  
├── Animations/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# Animations, skeletons, blend spaces  
├── Interfaces/       
├── Data/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# DataAssets, dataTables, curveTables, configs
<br>
<br>
<br>
# Maps presets

To be able to work simultaneously on the same map, it's needed to activate the use external actors option in the world settings :  
![image](https://github.com/user-attachments/assets/c56b7dd5-ab8e-42f8-b75d-d0aca64eb47f)  
Once activated, the map will store all the actors in different files so it will avoid conflicts if you're not editing the same actor.