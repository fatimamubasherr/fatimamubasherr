<p align="center">
  <img src="profile-banner.PNG" width="100%" alt="Fatima's research desk">
</p>
<div align="center">

# Fatima Mubasher

**Software Engineering · Applied AI · Computer Vision**

New York · Philadelphia · Lahore

</div>

I learned to spot a problem in a garment sample long before I learned to train a model.

I’m completing a **bachelor’s degree in computer science** and co-founded **Riabeel Botanical Beauty**. I build software for problems I’ve worked on firsthand, from tracking a shipment to deciding which garments need a second inspection.

I’m interested in **forward deployed engineering**, **full-stack development** and **machine learning** roles where I can work directly with the people using what I build.

## Applied AI & computer vision

### GarmentVision · Automated visual inspection

Since 2018, I’ve worked in garment production at **PC**, my family’s factory in Lahore. One of my favourite decisions involved a girls’ coat. The sample fell straight from the shoulders, so I worked with our pattern maker to give it an A-line silhouette. We adopted the new cut across the collection.

Our team knew the change was deliberate. A model trained on the original cut might flag the revision. **The better coat could be the anomaly.**

For **GarmentVision**, my quality control prototype, I converted polygon annotations into bounding boxes for roughly **2,000 training images**. I used YOLOv8 for object detection and built a Streamlit dashboard where reviewers can inspect cuts, holes, stains and thread defects by production line.

### [Adaptive Visual Intelligence](https://github.com/fatimamubasherr/adaptive-visual-intelligence) · Research in progress

A change in fabric, lighting or cut can shift the distribution of images a model sees. I’m exploring **active learning** as a way to adapt to that shift with limited human feedback.

> If an inspector could review just five images from a new production line, which five should the model show them?

My proposed experiment compares random sampling with uncertainty sampling. I’d give each approach the same labelling budget, then measure missed defects and false alarms on a separate set of images from the new line.

## Selected engineering projects

**[Travlr Getaways](https://github.com/fatimamubasherr/cs465_full_stack_web_application) · Full-stack web development**  
I connected an Angular admin interface to a Node.js and Express REST API backed by MongoDB. I added JWT authentication for operations that change trip records and documented how to test access with valid, missing and invalid tokens.  
[API routes](https://github.com/fatimamubasherr/cs465_full_stack_web_application/blob/main/app_api/routes/index.js) · [Postman tests and browser checks](https://github.com/fatimamubasherr/cs465_full_stack_web_application/blob/main/MODULE7_TESTING.md)

**[Search and rescue dashboard](https://github.com/fatimamubasherr/cs499-capstone-portfolio) · Python and MongoDB**  
For my capstone, I redesigned [my original dashboard](https://github.com/fatimamubasherr/cs340_client_server_development) to rank dogs for rescue training. I separated scoring logic from database queries, added pagination and used MongoDB indexes and aggregation pipelines to support search.

**[Treasure maze agent](https://github.com/fatimamubasherr/cs340_current_emerging_trends) · Deep reinforcement learning**  
I implemented a deep Q-learning agent in a supplied maze environment. The agent learns from past moves through experience replay and balances exploring new routes with following familiar ones.

**[Interactive 3D scene](https://github.com/fatimamubasherr/cs330-graphic-visualization) · C++ and OpenGL**  
I built a navigable scene with custom geometry, textures, lighting and camera controls. Proof that I can, in fact, create a world and still get lost in it.

## Product development & systems integration

**Riabeel Botanical Beauty · Co-founder and Vice President**  
I built our Shopify storefront and configured the ORIO shipping integration so our team can book shipments and track delivery updates. I also co-designed our best-selling product, an oak gua sha tool, with my mum and sisters. We worked with a woodworker to turn our sketches into the finished piece.

I’m especially proud of that one. I had a hand in everything from the curve of the wood to the shipping label.

**PC Manufacturers · Manufacturing operations and business systems**  
In 2021, I led the accounting team’s move from paper records to digital tracking at our factory of roughly 200 people. I set up the team’s computers and built Excel and Google Sheets workflows for inventory, incoming materials and outbound shipments. My production work also covers supplier coordination, sampling and quality control.

## Technical skills

- **Languages** · Python, JavaScript, Java, C++, SQL
- **Machine learning and vision** · PyTorch, OpenCV, YOLOv8, Streamlit
- **Web and data** · Angular, Node.js, Express, REST APIs, MongoDB, PostgreSQL
- **Workflow automation and testing** · Docker, n8n, Postman, JUnit 5, Git

---

<div align="center">

*The question I keep coming back to*

**How little human feedback does a visual system need to adapt to a place it’s never seen before?**

୨୧

</div>
