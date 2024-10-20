# Conference Poster & Promotional Material
![DECO3500_Poster](https://github.com/user-attachments/assets/8df1c33a-05c4-4af0-9610-d264932af396)
> Conference Poster

![1](https://github.com/user-attachments/assets/c163244f-5cd4-4e3d-9115-040c2e3a1f2a)
![2](https://github.com/user-attachments/assets/04b5dd1e-e390-4714-adcf-fe3425615daa)
> Project Introduction Brochure 

![Social and Mobile Flyer](https://github.com/user-attachments/assets/26b11712-ec56-4182-83ab-807f96bdc1b6)
> Social and Mobile Flyer

[![Another View](https://github.com/user-attachments/assets/28d31578-4be8-43c4-b472-83da39829f68)](https://drive.google.com/file/d/1ISD2HqIUpZ9XGWkzqZ_7iS5E2Vyx1oz4/view?usp=sharing)
> Project Video

# Prototype Link
[Link to Prototype](https://github.com/ciaranhr/DECO3500-group30)

## To deploy and use the prototype.

# Summary
## Domain
Enhancing the art museum experience through interactive user-led activities.

## Problem Space
Our problem space focuses on allowing users to learn more about the artwork they are viewing, allowing for a deeper connection with the artwork and more opportunities for discussion and sharing with companions.

## Project Introduction

The objective of this augmented reality (AR) application is to enhance user engagement with artwork by providing an interactive and socially immersive experience. The app allows users to capture an artwork via their mobile device, decompose its visual elements, and generate a corresponding colour scheme. This artwork is then utilized to render a three-dimensional (3D) object, such as a ball, which serves as the central medium for interaction. Through the use of AR, users can not only visualize the artwork’s decomposition but also share the 3D object with friends in real time. The social feature is further augmented by the ability to associate location and artwork information with the shared object, fostering a collaborative and enriched exploration of art. By incorporating elements of social connectivity and interactive 3D modelling, the application transforms the traditional, often solitary, experience of viewing art into a dynamic, shared encounter that engages users on multiple sensory levels. This approach to art engagement not only promotes deeper artistic appreciation but also introduces novel forms of interpersonal interaction within the context of a museum or gallery setting.

## Target Audience
* museum visitors who seek more technology-based interaction with artworks. 
* art enthusiasts who want to engage with artwork in innovative ways.

## Key Features
### Spatially: Museum Heatmap
Heatmap over art museum floor plan to present visitor numbers throughout the museum. Making visitors aware of which areas are busier and which artworks are popular.
### Artistically: Artwork Deconstruction
Users scans artworks which visually breaks down elements such as visual composition, brushstrokes, materials used and details directly on the artwork. Highlights the colour scheme used in the artwork.
> * Artwork decomposition 
> * Colour scheme generation
### Socially: Artwork Sharing
Engaging way to share artwork by creating a 3D ball out of the artwork and throwing it to a companion, which then appear on their app.
> * 3D object rendering (ball): Social sharing and interaction with location data

## Research & Concept Development
<img width="1222" alt="Screenshot 2024-10-17 at 16 03 17" src="https://github.com/user-attachments/assets/636a4d24-dd00-4473-81c4-7ddd6bf4fc7e">

User Research: 
The research focused on how museum visitors engage with art and AR technology, highlighting key preferences and pain points. Visitors expressed a desire for more interactive experiences with the artwork, wanting to engage directly with the pieces rather than passively viewing them. Additionally, many visitors valued the ability to quickly locate friends when separated, emphasizing the importance of social interaction during their museum visit. The app aims to address these needs by offering interactive AR features with artwork and real-time friend location sharing.

Technical Research: 
The app development involves the use of Unity for AR features, utilizing Lens Studio for advanced rendering capabilities. Networking technologies are employed to enable users to share interactive 3D objects, enhancing collaborative experiences. Image analysis plays a key role in artwork decomposition, allowing the app to break down the visual elements of a piece for deeper user engagement.

Artistic Decomposition and Colour Scheme Generation: 
Artwork decomposition in the app involves analyzing the visual elements of an artwork, such as shapes, colours, and textures. The app captures the artwork through the camera and then uses image analysis algorithms to break down these elements and generate a unique colour palette. This colour palette is then presented to the user, offering insights into the artwork's composition and style. This feature enriches the user experience by helping visitors better understand the visual language of the art and fostering a deeper appreciation of the artist's techniques. It also enables users to explore the artwork's details in a more hands-on manner, aligning with their desire for interactive engagement.

# Design Process

<img width="781" alt="Screenshot 2024-10-17 at 16 01 06" src="https://github.com/user-attachments/assets/3dc22295-1410-4cdd-9a7e-01ec707ed6e1">

## **Stage 1: Ideation**
* Conceptualization: Outline the initial concept of allowing users to capture artwork with their phone cameras and generate a color scheme. Explain the idea of creating a 3D object (the ball) from the artwork and adding social interaction capabilities.

<img width="1323" alt="Screenshot 2024-10-17 at 16 05 20" src="https://github.com/user-attachments/assets/b3156d2c-5323-41e3-9629-e2dee8a88da1">

## **Stage 2: Wireframing and Prototyping**
* Wireframe Design: Describe how the app’s user interface (UI) will look at each key stage (e.g., capture screen, color scheme display, 3D object generation, sharing interface). Consider tools like Figma for the high-fidelity prototype.
* Low-Fidelity Prototyping: Explain the initial prototypes built to test UI/UX flow, focusing on intuitive capture, the rendering process, and how users throw or share the ball.

## **Stage 3: User Interaction Design**
* Camera Integration: Describe how the camera will capture artwork, with considerations for focus, angle, and lighting.
* Color Scheme Generation: Explain the algorithm or method used to decompose the artwork and extract the dominant colors. Outline how the color scheme is visually represented to the user.
* 3D Object Rendering: Detail how the 3D ball will be generated based on the extracted colors. Mention physics-based interaction, materials, and how the ball’s design relates to the artwork.
* Sharing Mechanism and Social Features:
* Location Info: Explain how location information is integrated into the sharing process, allowing users to know where their friends are in relation to the artwork.
* Throwing the Ball: Discuss how users can throw the ball to their friends, possibly through gestures or taps on their screen. Include details on how the AR environment will visualize this interaction.

## **Stage 4: Technical Development**
* Platform & Tools: Specify the development environment (e.g., Unity with AR Foundation, networking SDKs for multiplayer functionality, image analysis libraries for color extraction).
* Architecture Design:
Artwork Decomposition Algorithm: Detail the algorithm or libraries used for image processing to decompose the artwork and generate the color scheme.
* 3D Object Creation: Explain how Unity will be used to render the 3D object based on the color scheme.
* Networking and Sharing: Describe the technologies used for sharing the 3D object between users (e.g., Photon PUN for multiplayer interaction, location services for sharing the artwork info and user location).
* Challenges & Solutions: Discuss any technical challenges faced during development, such as latency in AR object sharing or ensuring smooth rendering, and how they were addressed.

## **Stage 5: Testing & Iteration**
* User Testing: Describe how you plan to test the app with users in a museum or art gallery environment. Include feedback collection methods for improving usability and engagement.
* Iteration: Highlight how feedback from user tests was used to refine the app. This might include improving the color generation algorithm, enhancing the ease of throwing the ball or optimizing location data sharing.

## **Stage 6: Final Prototype & Implementation**
* 3D Object Sharing Final Design: Present the final design of how users can share and interact with the 3D object, complete with location and artwork details.
* AR Experience: Describe the final AR experience in detail, from capturing the artwork to seeing the ball interact in the space with friends.
* Multiplayer Interaction: Explain how the social component works in the final version, including location-based sharing, and the feedback users see when they throw or receive the ball.

## **Stage 7: Conclusion**
* Summary of Impact: Recap the user benefits of the AR app, focusing on increased engagement with art and the novel experience of social interaction around artwork.
* Future Improvements: Discuss potential future updates, such as adding more advanced image decomposition techniques or expanding social features.

# Roles and Responsibilities
| Team Member | Ciaran Huang-Ryan | Shyue Iong Agnes Sun (Agnes) | Jingqi Xu (Jackie) | Yung-Hsuan Yeh (Sharon) |
| -------------| ------------- | ------------- | ------------- | ------------- |
| Responsibilities | Programming, Technical Prototyping implementation  | Conducting user research, prototyping, communication and documentation  | Organise team meetings, prototype design, hardware and Unity implementation  | Creating paper wireframe and mockup, Figma prototype development, documentation  |
| Role/s | Programming, Github Issue management  | Leader,  user centred design, documentation  | Prototyping, physical computing  | UI/UX design, prototype development  | 

# References

