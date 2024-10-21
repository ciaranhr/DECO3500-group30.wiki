# Design Iterations and Ideation of Features

### Heat Map
Initially an idea for providing information to users about the space they are in. The heat map provides information on density of Museum goers in particular locations of the museum. The idea for use would be that users can take that information and adapt it to their individual experience within the museum space as required ie. users head towards a busier section seeking to find more popular works, or quieter sections for a more individual experience.

Technically the heatmap would be working depending on real time updates of the population within the museum taking data from sensors within the space to establish estimates of numbers within certain rooms. This can then be translated to colour gradients that are brought up on the map.

The heat map would have the capability of users to also click pop ups and see further information about rooms and what kind of spaces they are, to also aid in their navigation decisions.

Further iterations of the heatmap include the potential to include the heatmap within the AR lens format as a 3d model. A prototype model of the space in Queensland Art Gallery was done as a preview to where this might be taken. This would involve having points of image tracking around the museum where a 3d model of the space with heat map overlayed appears on the AR lens. This would maintain a more seamless interaction within the app, keeping its purpose very much in line with an AR interaction that is used to traverse a museum, and minimising the amount of time users engage with the app over the exhibits.

### Composition Breakdowns
Ideas for providing options to users to engage with particular exhibits that they find personally impactful. Original idea: Users are able to view overlays of just composition decisions that have been made by the artists. This feature would highlight lines over the piece of work in relevant locations with captions done by artists collected by curators about decision they had made (how it was used to create emotion/meaning/feel/sensation/etc).

This feature was added to with suggestions and user interview data. A few people spoke about the potential benefits of being able to identify colour information on art pieces. Along the same space as composition breakdwon a feature could be devloped alongside for colour breakdown. This would allow users to see colours through the AR lens pulled from the art piece, allowing indivduals options for pallete reconstruction that people can use as inspiration in other places in their lives or simply to just learn more about the choices of colours artists had used. In early iterations hex codes were given to allow for this. Further iterations of this feature would ideally include caption information from artists as well detailing colour choices made in the same vein as the composition breakdowns.

Technically this is all acheived through image tracking software in built in modern mobile devices. This software is utilised by the application to link to particular works of art (potentially only specific pieces that are identified within the museum) and overlay the information that has been provided by curators. To enable the throughput of information there would need to be infrastructure provided (DB, networking security infrastructure, interfacing software potentially a linked web application) that then allow museum curators and artists to add their input into the application to be applied over art works).

Suggestions from trade-show to include in future might be:
* a freeze feature over the AR overlay so users could read about art pieces without requiring them to hold up the camera to the art piece as they learn more.
* incorporating a more interactive composition breakdwon. This might include something like having lines be highlighted in certain places of the artwork which would draw the user to click and find out more information about a particular part of the piece of work. Deconstructions could contain more information in this way

### Sharing feature
A feature which was designed for enabling the social aspect of museum navigation. When exploring museums the possibility of where you go and how you navigate with your friends is numerous. Often friends would be moving apart as certain pieces of art are more impactful or drawing the eye more. Fitting in to this aspect of the domain space, the share feature allows for users who do split up and are finding particular pieces of interest, to then share that with their friends within the museum.

The feature would be through the AR application if a particular piece is particularly inspiring it might make sense to the user to then pull up the lens, and observe more information or share to other users. They can through a simple action pull a small ball represenation of the artwork towards the direction of where their friend is located in real space. The other user would then be able to see that nofication and identify that their friend is in a particular part of the exhibit and is viewing a particular piece. This could fit into the navigation of the museum in many ways, allowing for interest to be highlighted about a piece and shared with a friend, inciting discussion, and also pulling friends together on a piece of art they could mutually appreciate.

Technical connection of this would be done by creating small networks on museum entry, within groups, having these networks linked into the application, and who can be seen as the ball is being shared.

Suggestions from trade-show to include in further iterations might be:
* Allowing for the sharing to multiple friends (this could be an extension of the throw where multiple balls can be thrown to multiple friends, although there might be potential for too much clutter there, would need to be explored)
* Allowing for the sent art pieces to be viewed/ saved in memory, potential for discussion of the pieces after the museum experience then as well

