## Establishing functions 

| Serial No. | Functions from User Perspective | Functions from Designer perspective |
|------------|---------------------------------|-------------------------------------|
|1|Sensitive to surrounding lights|Should be able to detect light level|
| | |Should be able to send commands due to the current light level|
| | |Should perform the certain task due to the command|
|2|Must be remotely controllable| Must be able to accept user command|
| | | Must perform the certain task specified by the user command|
| | | Must indicate completion of task|
| | | Must indicate if the task is already being performed |
|3|The artifact should include some kind of movement| The patterns in artifact must move|
| | | The movement should be calculated in such a way that aesthetic patterns are created|
|4| We should be able to change the patterns| create multiple possible movements|
| | | Name the different movements created |
| | | Accept user command for the desired pattern|
| | | Read command and perform specified pattern|
|5|Should be able to turn on and off when desired form anywhere| Read command made from large distance|
| | | perform the certain task specified by the command|
|6|Should be able to select speed| Create options for varying speed|
| | | Display the current speed option|
| | | Accept command for required speed among the available options|
| | | Change speed to selected option |
| | | Display selected speed option |
|7|Should continue to run during power-cut|Must provide battery back-up|
| | |The artifact should run on battery when there is no supply of power from mains|
| | | Battery should recharge when supply from mains returns|
| | | Should display if the artifact is running on battery or mains|







## Morphological Chart

| Serial No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 |
|------------|--------------|---------|---------|---------|---------|
| 1 | Show motion | Motors ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS4gnGk1zEBi28Uzs9o68Ok2uTX_Pon-4oJHw&usqp=CAU) | Gear mechanism ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTdYMdh9irXHz-jGfkzl9Gd1o0awcfN_JXQEA&usqp=CAU)  | Ball bearings ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ2dA2F6-ggEtVheTelLNMfoYzrLFdxET-0Qw&usqp=CAU) | Spring mechanism ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRA98eD5Skg37Eu5PTKUvwlrrRrVK3lLFjijg&usqp=CAU)
| 2 | Generate patterns by motion | Rotational/Circular ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR2EMXUuhD8X8puaQU01ZBUvgfujxF1ziSN4Q&usqp=CAU) | Oscillation/To and fro ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTGsRoyOQjSw7Pxq9KFlTH8SArgVbCANWaJFQ&usqp=CAU) | Opening and closing (like flower petals) ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRn0EwPimv-91Huwyh6Ioy-sXJKuWq6pZ7i4Q&usqp=CAU) | Combination ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ-HKioRfoASOohURblADWBFP0e2Yo0novv_Ywv0a9C1o6LB9XQv3YuSulUQpchcljPNIk&usqp=CAU) |
| 3 | Control speeds and direction of motion | Regulator knob ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQgg_LhsbuIIBxIf6kSEXF9yW3BuER8HNr8x49C90ZoyS3xbzB24gdxCLpZRr-2hzZxlfw&usqp=CAU) | Remote ![](https://camo.githubusercontent.com/83fb28e783f09c4cfd601c2e76962c47432e53058ab79757fd9893d4979fc904/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e64394763536c454344523559746a5f7651457a61416e754455643748726c4f53483167685a49776726757371703d434155) | Phone ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSHjgCdlE73rUdy7IXJxI0s7oS6CAeYrPpXSNoGOPkDoidukarvy8aP-aq9EWrPNgzGTDY&usqp=CAU) | Voice sensor ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQCQapEe-MvXGDhor9dLA8LeXr1bLBNjyMV7COaTe4csyd4c0IPYhekYrya_cnp6NKqGWE&usqp=CAU) |
| 4 | Vary intensities of light | Regulator Knob  ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQgg_LhsbuIIBxIf6kSEXF9yW3BuER8HNr8x49C90ZoyS3xbzB24gdxCLpZRr-2hzZxlfw&usqp=CAU) | Remote ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSlECDR5Ytj_vQEzaAnuDUd7HrlOSH1ghZIwg&usqp=CAU) | Phone ![](https://camo.githubusercontent.com/4a7a165d541fccd28b5c10e512d365045bd01916d28c10175e62799df88f11cc/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e6439476353486a6743646c453733725564793749584a78493073376f53364341655972507058534e6f474f506b446f6964756b617276793861502d617139455772504e677a4754445926757371703d434155) | LDR sensor ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRBZW5fGi9HfBkXNtIzjnTEZGHp8tB2dIA5OQ&usqp=CAU) | 
| 5 | Detect surrounding light levels and adjust the intensity of lights accordingly | LDR sensor  ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRBZW5fGi9HfBkXNtIzjnTEZGHp8tB2dIA5OQ&usqp=CAU) | Inbuilt light timer ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSHKjSwxx9jmSE9QT4rrfgLn_UgYIMrreCgfA&usqp=CAU) | PIR sensor ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSNRd0w3fGmiu5JAyx12b2DTP4PFc8FOncwAg&usqp=CAU) 
| 6 | Accept commands from large distances | Remote ![](https://camo.githubusercontent.com/83fb28e783f09c4cfd601c2e76962c47432e53058ab79757fd9893d4979fc904/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e64394763536c454344523559746a5f7651457a61416e754455643748726c4f53483167685a49776726757371703d434155) | Phone ![](https://camo.githubusercontent.com/4a7a165d541fccd28b5c10e512d365045bd01916d28c10175e62799df88f11cc/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e6439476353486a6743646c453733725564793749584a78493073376f53364341655972507058534e6f474f506b446f6964756b617276793861502d617139455772504e677a4754445926757371703d434155) | Voice sensor ![](https://camo.githubusercontent.com/82deab3582a03a665760f3e4ff3d11d7a43f30f71de21de1d217c37b05cd6149/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e64394763514351617045652d4d76584744686f7239644c41384c65587231624c424e6a794d5637434f615465346373796434633049505968656b597279615f636e70364e4b7147574526757371703d434155) | Hand gestures ![](https://images-na.ssl-images-amazon.com/images/I/51ZJHqxVGsL._AC_SY1000_.jpg) |
| 7 | Turn on and off according to requirements | Switch ![](https://images-eu.ssl-images-amazon.com/images/I/21psALviAtL._QL70_ML2_.jpg) | Remote ![](https://camo.githubusercontent.com/83fb28e783f09c4cfd601c2e76962c47432e53058ab79757fd9893d4979fc904/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e64394763536c454344523559746a5f7651457a61416e754455643748726c4f53483167685a49776726757371703d434155) | Phone ![](https://camo.githubusercontent.com/4a7a165d541fccd28b5c10e512d365045bd01916d28c10175e62799df88f11cc/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e6439476353486a6743646c453733725564793749584a78493073376f53364341655972507058534e6f474f506b446f6964756b617276793861502d617139455772504e677a4754445926757371703d434155) |  Voice sensor ![](https://camo.githubusercontent.com/82deab3582a03a665760f3e4ff3d11d7a43f30f71de21de1d217c37b05cd6149/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e64394763514351617045652d4d76584744686f7239644c41384c65587231624c424e6a794d5637434f615465346373796434633049505968656b597279615f636e70364e4b7147574526757371703d434155) |
| 8 | Provision to be mounted on wall | Slot ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTpTpklYTBumUh5r1MEnK5aw9ww81RDi48Oitn5PgC6rYZOauG8Qdq6RZxIsWKpyR60n-U&usqp=CAU) | Clutter free hanging wire ![](https://cdn.shopify.com/s/files/1/0116/7317/4112/files/wire_medium.jpg?v=1579126886) | Magnetic hanging hardware ![](https://cdn.shopify.com/s/files/1/0116/7317/4112/files/magnetic-hanging-hardware-1_1_medium.jpg?v=1579126710) | Screws ![](https://cdn.shopify.com/s/files/1/0116/7317/4112/files/screw_medium.jpg?v=1579127015) | 
 
## Conceptual design 1
![](https://github.com/O-Division-2020-2021-Even/Repo-7/blob/main/wiki_images/Untitled-2.jpg)
## Conceptual design 2
![](https://github.com/O-Division-2020-2021-Even/Repo-7/blob/main/wiki_images/WhatsApp%20Image%202021-06-07%20at%2011.05.51%20PM.jpeg)
## Conceptual design 3
![](https://github.com/O-Division-2020-2021-Even/Repo-7/blob/main/wiki_images/WhatsApp%20Image%202021-06-07%20at%2011.05.51%20PM%20(1).jpeg)
## Conceptual design 4
![](https://github.com/O-Division-2020-2021-Even/Repo-7/blob/main/wiki_images/WhatsApp%20Image%202021-06-07%20at%2011.05.51%20PM%20(2).jpeg)