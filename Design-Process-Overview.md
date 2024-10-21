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
### 1. Download/Clone Project Files
Clone or download the project files from the link.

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
Users scan artworks that visually breaks down elements such as visual composition, brushstrokes, materials used and details directly on the artwork. Highlights the colour scheme used in the artwork.
> * Artwork decomposition 
> * Colour scheme generation
### Social Exploration: Artwork Sharing
The engaging way to share artwork by creating a 3D ball out of the artwork and throwing it to a companion, which then appear on their app.
> * 3D object rendering (ball): Social sharing and interaction with location data

## Research & Concept Development
<img width="1222" alt="Screenshot 2024-10-17 at 16 03 17" src="https://github.com/user-attachments/assets/636a4d24-dd00-4473-81c4-7ddd6bf4fc7e">

> Excerpts of user interviews and observations organised into themes to be translated into design requirements

### User Research
The research focused on how museum visitors engage with art and AR technology, highlighting key preferences and pain points. Visitors expressed a desire for more interactive experiences with the artwork, wanting to engage directly with the pieces rather than passively viewing them. Additionally, many visitors valued the ability to quickly locate friends when separated, emphasising the importance of social interaction during their museum visit. The app aims to address these needs by offering interactive AR features with artwork and real-time friend location sharing.

### Technical Development
The app was developed using Unity AR using the AR Foundation framework and its image tracking component. The core feature of artwork deconstruction was functional, while the heatmap feature was simulated.

### Artistic Deconstruction
Artwork deconstruction in the app involves overlaying and emphasising the visual elements of an artwork, such as shapes, colours, and textures. The app captures the artwork through the camera and then uses image tracking to overlay chosen visual elements on top of the artwork. Buttons on top the artwork allow users to toggle the different visual elements. This feature enriches the user experience by helping visitors better understand the visual language of the art and fostering a deeper appreciation of the artist's techniques. It also enables users to explore the artwork's details in a more hands-on manner, aligning with their desire for interactive engagement.

# Design Process

<img width="781" alt="Screenshot 2024-10-17 at 16 01 06" src="https://github.com/user-attachments/assets/3dc22295-1410-4cdd-9a7e-01ec707ed6e1">

> Team workflow

## Stage 1: Ideation
The initial concept allows users to capture artwork using their phone camera, generating a colour scheme from the captured image. From this, the app creates a 3D object, like a ball, which embodies the colours of the artwork. Social interaction features let users share this 3D ball with friends in the AR environment, encouraging engagement with both the art and each other.

<img width="1323" alt="Screenshot 2024-10-17 at 16 05 20" src="https://github.com/user-attachments/assets/b3156d2c-5323-41e3-9629-e2dee8a88da1">

## Stage 2: Wireframing and Prototyping
The app’s UI guides users through key stages: a capture screen for photographing artwork, a display of the generated colour scheme, a screen showing the 3D object creation, and a sharing interface. High-fidelity wireframes in Figma show these flows in detail. Initial low-fidelity prototypes focused on testing the user journey, ensuring intuitive capture, efficient rendering of the 3D ball, and easy sharing.

<img width="895" alt="Screenshot 2024-10-20 at 20 59 57" src="https://github.com/user-attachments/assets/790f37af-782e-4ce5-9f99-38f6f013a73c">

## Stage 3: User Interaction Design
The app uses the camera to capture artwork, considering aspects like focus, angle, and lighting for clarity. An algorithm decomposes the image, extracting dominant colours, which are then visually represented as a palette for the user. These colours inform the design of a 3D ball, which includes physics-based interactions and materials that reflect the artwork’s aesthetics. Social features allow users to see friends' locations relative to the artwork. Users can "throw" the ball to friends through gestures, with AR visuals showing the interaction and landing spot.

<img width="1000" alt="Screenshot 2024-10-20 at 20 59 36" src="https://github.com/user-attachments/assets/a4a05c43-b2ca-4cec-b73a-b6de4dd2b338">

## Stage 4: Technical Development
The app is developed using Unity with AR Foundation, networking SDKs, and image analysis and tracking libraries. An algorithm processes images to extract colour schemes, while Unity renders the 3D ball using the extracted palette. Multiplayer interaction is supported using Photon PUN for seamless object sharing, while location services enhance the social aspect by showing user positions. Challenges like minimizing latency during sharing and ensuring smooth AR rendering were addressed through network optimizations and performance tuning.

## Stage 5: Testing & Iteration
User testing was conducted in museum and gallery settings to assess usability and engagement. Feedback was gathered through surveys and observation, focusing on user interactions with the capture process, colour generation, and social sharing features. Iterations followed, improving the accuracy of the colour extraction, streamlining the gesture-based throwing mechanism, and refining how location data was shared and displayed.

## Stage 6: Final Prototype & Implementation
The final design enables users to capture artwork, generate a unique colour-based 3D object, and seamlessly share it with friends, complete with location details. The AR experience integrates these features, allowing users to see the ball interact in space and with friends. Multiplayer interactions now provide a smooth and engaging social element, with real-time feedback when users throw or receive the virtual ball, enhancing the museum experience.


# Roles and Responsibilities
| Team Member | Ciaran Huang-Ryan | Shyue Iong Agnes Sun (Agnes) | Jingqi Xu (Jackie) | Yung-Hsuan Yeh (Sharon) |
| -------------| ------------- | ------------- | ------------- | ------------- |
| Responsibilities | Programming, Technical Prototyping implementation  | Conducting user research, prototyping, communication and documentation  | Organise team meetings, prototype design, hardware and Unity implementation  | Creating paper wireframe and mockup, Figma prototype development, documentation  |
| Role/s | Programming, Github Issue management  | Leader,  user centred design, documentation  | Prototyping, physical computing  | UI/UX design, prototype development  | 



