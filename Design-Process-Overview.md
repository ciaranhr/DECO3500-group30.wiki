# Conference Poster & Promotional Material
![DECO3500_Poster](https://github.com/user-attachments/assets/8df1c33a-05c4-4af0-9610-d264932af396)
> Conference Poster

![1](https://github.com/user-attachments/assets/c163244f-5cd4-4e3d-9115-040c2e3a1f2a)
![2](https://github.com/user-attachments/assets/04b5dd1e-e390-4714-adcf-fe3425615daa)
> Project Introduction Brochure 

![Social and Mobile Flyer](https://github.com/user-attachments/assets/26b11712-ec56-4182-83ab-807f96bdc1b6)
> Social and Mobile Flyer

[![Another View](https://github.com/user-attachments/assets/28d31578-4be8-43c4-b472-83da39829f68)](https://drive.google.com/file/d/1ISD2HqIUpZ9XGWkzqZ_7iS5E2Vyx1oz4/view?usp=sharing)
> Project Video (Click image to view video)

# Prototype Link
[Link to Prototype](https://github.com/ciaranhr/DECO3500-group30)

## Instructions
To deploy and use the prototype:
Follow instruction in ReadMe file [ReadMe](https://github.com/ciaranhr/DECO3500-group30/blob/main/README.md)

# Summary
## Domain
Enhancing the art museum experience through interactive user-led activities.

## Problem Space
Prompting exhibit exploration and personalised interaction through visually presented information.

## Project Introduction

The objective of this augmented reality (AR) application is to enhance user engagement with the art museum, the artwork and their companions  by providing an interactive and socially immersive experience. The app allows users to capture an artwork via their mobile device, deconstruct its visual elements, and generate a corresponding colour scheme. This artwork is then utilised to render a three-dimensional (3D) object, such as a ball, which serves as the central medium for interaction. Through the use of AR, users can not only visualise the artwork’s visual elements but also share the artwork with companions in real-time. The social feature is further augmented by the ability to associate location and artwork information with the shared object, fostering a collaborative and enriched exploration of art. Users are able to view visitor number using a heatmap that shows the busiest and quietest areas of the museum. The application is a unique solution to the problem space by visually providing users with information they can use to personalise their art museum experience. Users can use the app to guide them, while still focusing on the artwork. 

## Target Audience
Art museum goers
* People looking to have fun
* People with cultural curiosity
* People navigating an unfamiliar space
* Wide range of tech literacy

## Key Features
### Spatial Exploration: Museum Heatmap
Heatmap over art museum floor plan to present visitor numbers throughout the museum. Making visitors aware of which areas are busier and which artworks are popular.
### Artistic Exploration: Artwork Deconstruction
Artwork deconstruction in the app involves overlaying and emphasising the visual elements of an artwork, such as shapes, colours, and textures. The app captures the artwork through the camera and then uses image tracking to overlay chosen visual elements on top of the artwork. Buttons on top the artwork allow users to toggle the different visual elements. This feature enriches the user experience by helping visitors better understand the visual language of the art and fostering a deeper appreciation of the artist's techniques. It also enables users to explore the artwork's details in a more hands-on manner, aligning with their desire for interactive engagement.
* Artwork decomposition 
* Colour scheme generation
### Social Exploration: Artwork Sharing
The engaging way to share artwork by creating a 3D ball out of the artwork and throwing it to a companion, which then appear on their app.
* 3D object rendering (ball): Social sharing and interaction with location data

# Design Process

<img width="781" alt="Screenshot 2024-10-17 at 16 01 06" src="https://github.com/user-attachments/assets/3dc22295-1410-4cdd-9a7e-01ec707ed6e1">

> Team workflow

## Stage 1: Research and Design Requirement Development
<img width="1222" alt="Screenshot 2024-10-17 at 16 03 17" src="https://github.com/user-attachments/assets/636a4d24-dd00-4473-81c4-7ddd6bf4fc7e">

> Excerpts of user interviews and observations organised into themes to be translated into design requirements

Existing literature was reviewed in relation to our domain, exploring existing solutions and existing domain frameworks and definitions. [(Literature)](https://github.com/ciaranhr/DECO3500-group30/wiki/Literature)

Open ended user interviews focused on how museum visitors engage with art and AR technology, highlighting key preferences and pain points. Visitors expressed a desire for more interactive experiences with the artwork, wanting to engage directly with the pieces rather than passively viewing them. Additionally, many visitors valued the ability to quickly locate friends when separated, emphasising the importance of social interaction during their museum visit. [(Interviews)](https://github.com/ciaranhr/DECO3500-group30/wiki/User-Interviews)

Observations were conducted at the Queensland Art Gallery and QAGOMA, to understand how art museum goers interact with artwork within the context. Visitors typically take their time to explore and spend time examining details in artwork that interests them. Currently technology such as large screens are not interacted with. [(Observations)](https://github.com/ciaranhr/DECO3500-group30/wiki/Observations)

These notes were then grouped into themes and translated into design requirements. [(Design Requirements)](https://github.com/ciaranhr/DECO3500-group30/wiki/Requirements)

## Stage 2: Ideation
Initally we explored a few ideas for how users might go about interacting within the museum space and what specific format to share art information would be best. Using musuem provided personal devices on museum entries with this sharing capability would be an option for allowing sharing among friends, but this could only fit certain museum layouts with a very linear style, as most have multiple exits and keeping track of devices may be an issue. Further ideas for in-built screens with the same sharing compabilites were discarded as having the fixed items would make personal sharing between individuals impossible. For this reason it made most sense as a mobile application for personal use within the space.  

<img width="1323" alt="Screenshot 2024-10-17 at 16 05 20" src="https://github.com/user-attachments/assets/b3156d2c-5323-41e3-9629-e2dee8a88da1">
> User scenario and storyboard, demonstrating how a user might use an app in an art museum and why an AR app at all

Using the design requirements, we ideated on concepts. The initial concept allows users to capture artwork using their phone camera, generating a colour scheme from the captured image. From this, the app creates a 3D object, like a ball, which embodies the colours of the artwork. Social interaction features let users share this 3D ball with friends in the AR environment, encouraging engagement with both the art and each other.

From this concept we generated a user scenario and a storyboard to understand how the app might be used in the context. [(Scenario)](https://github.com/ciaranhr/DECO3500-group30/wiki/Scenarios) [(Storyboard)](https://github.com/ciaranhr/DECO3500-group30/wiki/Storyboard)

## Stage 3: Wireframing and Prototyping
<img width="895" alt="Screenshot 2024-10-20 at 20 59 57" src="https://github.com/user-attachments/assets/790f37af-782e-4ce5-9f99-38f6f013a73c">

> Low fidelity Figma prototype, sketching out core screen and features required and layouts

Using Figma we created low-fidelity wireframes to create user flows and depict layouts. The app’s UI guides users through key stages: a capture screen for photographing artwork, a display of the generated colour scheme, a screen showing the 3D object creation, and a sharing interface. [(Low Fidelity Prototype)](https://github.com/ciaranhr/DECO3500-group30/wiki/Low-Fidelity-Prototype)

## Stage 4: Medium Fidelity Prototype
<img width="1000" alt="Screenshot 2024-10-20 at 20 59 36" src="https://github.com/user-attachments/assets/a4a05c43-b2ca-4cec-b73a-b6de4dd2b338">

> Medium fidelity prototype in Figma, depicting user flows, animation, interactions, colour scheme, layout 

Using the low-fidelity wireframe, medium fidelity prototype was developed in Figma. Through this prototype, we wanted to develop the interactions and screen required. The team also wanted to test this prototype with users to understand how users would use our features and what issues there may be. This prototype also gave the team a better idea of the core functions to develop for the final interactive prototype and what secondary simulations were required. [(Medium Prototype)](https://github.com/ciaranhr/DECO3500-group30/wiki/Low-Fidelity-Prototype)

## Stage 5: User Testing
User testing was conducted with art museum goers to assess usability and engagement using the medium fidelity Figma prototype. Feedback was gathered through a Think Aloud protocol, focusing on user interactions with the capture process, colour generation, and social sharing features. Users enjoyed the visual presentation of information and the novel way of interacting with artwork and it's associated information. Users noted that artwork should remain the focus of the interaction and that error prevention and explanations were required. [(User Testing)](https://github.com/ciaranhr/DECO3500-group30/wiki/User-Testing:-Round-1)

## Stage 6: Technical Development
The team decided that to build the core function of the artwork deconstruction, overlaying the Mona Lisa with information on its visual composition and colour scheme. The 3D sharing functionality was simulated due to the work required to create a networked application. The heatmap functionality was also simulated due to the lack of visitor number data. The app was developed using Unity AR using the AR Foundation framework and its image tracking component. 


## Stage 7: Final Prototype & User Testing
[<img width="372" alt="image" src="https://github.com/user-attachments/assets/f783183b-c611-44b8-ba33-3d4120cbaaa4">](https://drive.google.com/file/d/1nk5OTb3Xadd5f3cxTzz-XO0-wf1IX8Hm/view?usp=sharing)

> Video showing how our interactive prototype works (Click to view video)


[<img width="376" alt="image" src="https://github.com/user-attachments/assets/b148980b-97e9-438b-b743-36288abcf902">](https://drive.google.com/file/d/12fLZgQu2oTM2rcJdMgUvJiQMSpVWCoaW/view?usp=sharing)

> Simulated 3d sharing features with Figma (Click to view video)

The final interactive prototype allowed users to scan an image of the Mona Lisa and "deconstruct" the artwork by viewing its visual composition overlaid on top of it. The app also provided some textual information on the visual composition and the colour scheme. The heatmap functionality showed a static art museum with a heatmap overlaid. The simulated sharing functionality allowed users to move around an art ball with the artwork. A secondary Figma prototype showed how a person would "throw" a ball to a companion and how the companion would receive it.
[(High Fidelity Prototype)](https://github.com/ciaranhr/DECO3500-group30/wiki/High-Fidelty-Prototype)
[(User Testing: Round 2)](https://github.com/ciaranhr/DECO3500-group30/wiki/User-Testing:-Round-2)

# Roles and Responsibilities
| Team Member | Ciaran Huang-Ryan | Shyue Iong Agnes Sun (Agnes) | Jingqi Xu (Jackie) | Yung-Hsuan Yeh (Sharon) |
| -------------| ------------- | ------------- | ------------- | ------------- |
| Responsibilities | Programming, Technical Prototyping implementation  | Conducting user research, prototyping, communication and documentation  | Organise team meetings, prototype design, Unity to iOS deployment  | Creating paper wireframe and mockup, Figma prototype development, documentation  |
| Role/s | Programming, user research | Leader,  user centred design, documentation  | Prototyping, demo implementation  | UI/UX design, prototype development  | 



