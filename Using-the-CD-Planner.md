# Using the CD Planner

## Creating the Plan

1. Use the `/vbm` command to open the *Boss mod config* window.

2. Click on the *Modules* tab on the top.

![image](https://github.com/user-attachments/assets/114a1a0b-a3e8-4c31-9926-cee45dde1905)

3. Find the encounter you want to create a plan for. You can narrow down the list by right clicking an expansion or content type on the left. This will filter the list on the right.

![image](https://github.com/user-attachments/assets/595556b6-f93f-405c-91a1-7cc83b327e6d)

4. Expand the encounter you want to create a plan for.

![image](https://github.com/user-attachments/assets/2e8e0a88-39d0-4a58-ba5e-fa3ded5e8eae)

5. Click on the clipboard icon and then click on *New plan for <JOB>*.

![image](https://github.com/user-attachments/assets/5d2498d3-bf0a-4120-9267-1f00ec64803e)

6. Input a name for the plan to the left of the *Name* text. Each plan is unique to a job, so feel free to name it something like "MCH M1S".

![image](https://github.com/user-attachments/assets/5faa1104-0d87-4711-bbe4-1410712693d1)

7. Select *Modules* at the top and select the ones you want to be active during the encounter.

![image](https://github.com/user-attachments/assets/0d32dd31-e50e-4146-90df-7f2b59e485d9)
![image](https://github.com/user-attachments/assets/89cf355f-e402-4aaa-bd64-31b75a0aec1c)

8. You will notice a lot of "tracks" appear, each with relevant abilities to the modules you selected. In this case, *Utility: MCH* shows tracks for Dismantle, Tactician, and Arm's Length (ArmsL). *Phys Ranged AI* shows tracks for Sprint, Second Wind (SecondWind), Limit Break (LB), Peloton, and Head Graze. Lastly, *xan MCH* shows tracks for AOE, Buffs, and Automaton Queen. The Target track is always present. These are subject to change depending on how the modules are developed.

![image](https://github.com/user-attachments/assets/a94f0634-ab0e-483e-aa0b-3098c61cc83b)

9. On the left side of the window, there will be a timeline with boss abilities (and notes, i.e. Proteans 1, Proteans 2) called out. These are for you to reference while creating your CD plan.

![image](https://github.com/user-attachments/assets/0a396717-2a01-4c05-a884-d735daab4869)

10. Proteans 1 and Proteans 2 are large damage events in the very beginning of the fight. Let's assume I want to cast Tactician right before those abilities cause damage. Under the Tactician track, I am going to click and drag before the the Proteans 1 ability happens. Note that you can right-click any ability usages on a track to delete them.

![image](https://github.com/user-attachments/assets/40a1afd0-3515-49ab-a412-13380ab9f1a9)

11. You'll notice that a yellow line formed, as well as a lighter colored blue line. The yellow area indicates a *cast window*, so your autorotation will prioritize casting Tactician in this window, as early as it can. It's advised to make this window at least 2-3 seconds so you can fit in other OGCD casts. If you pass the cast window while casting higher priority rotation spells, VBM will not cast the ability late. The lighter colored line indicates the cooldown for the ability. When the line disappears, the cooldown is over and you can add another use of it to the plan.

![image](https://github.com/user-attachments/assets/d9d6dc61-477d-497a-bc87-d8576cfff211)

12. If you double-click the ability usage (yellow or light blue section), it will display options for that ability. Depending on the ability, you may want to set a target because *Automatic* targeting defaults to yourself (so it will not work for Dismantle, for instance). You can also set the area to _not_ use an ability, which may be useful for things like forcing your autorotation use single target abilities (like for UwU feathers).

![image](https://github.com/user-attachments/assets/9f329dc1-7c09-4a98-879d-b24f876e41d1)
![image](https://github.com/user-attachments/assets/103eb6b7-2876-4b3c-a93f-1f5a42cefda6)
![image](https://github.com/user-attachments/assets/a475777b-48ac-4c56-951d-cbf8488b7ee9)

13. Some abilities, such as Sprint, also show how long they last in bright green.

![image](https://github.com/user-attachments/assets/167f450f-0a2d-4075-9b46-c91782a017d7)

14. When you're done editing, make sure to click *Save* in the top left.

![image](https://github.com/user-attachments/assets/17e3d61b-5b82-48b9-a639-bf819593848f)

## Using the Plan

1. Make sure your *Show in-game UI* setting is enabled under *Configs* and *Autorotation settings*.

![image](https://github.com/user-attachments/assets/4b2edabb-9a94-4c4d-8b29-a5b9746c8b8a)

2. Inside the fight, the autorotation module will have a *Timeline* option.

![image](https://github.com/user-attachments/assets/360d7dfb-4dd7-4c4b-b3c8-6398ebad74ae)

3. Under *Timeline*, select the new CD plan you just made.

![image](https://github.com/user-attachments/assets/fb4397f8-f880-49d3-ae6d-8fad4a6fdfb0)

4. In order to make sure the plan gets used, verify that the *X* IS NOT RED and the autorotation preset you made IS NOT YELLOW. The red X prevents ANY autorotation from happening and selecting the autorotation preset (when it is yellow) overrides your CD plan!

![image](https://github.com/user-attachments/assets/05838666-2d15-4e18-aa76-907faf0102d8)
![image](https://github.com/user-attachments/assets/3e7c988d-adbb-429f-ac4f-936701b883e4)