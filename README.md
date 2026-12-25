# CapstoneProject2026-Berlin-Germany
Repository for the city Berlin, Germany as part of the Capstone Project 2026 at the University of Vienna.  

Author: Nelly Dorrmann

Date: 17.12.2026

## Description
The project includes AI generated content about perceptions of the city Berlin from different perspectives. The perspectives as well as different models and configurations are compared with each other regarding semantic and spatial signatures. The same procedure is applied to human written data that was sourced from various websites such as encyclopedias, travel guides and chat forums. 
In the second step the generated outputs are compared with the human data to reveal their similarities and discrepancies regarding the content of the texts as well as the geographic and named entities. 

## Data
The repository includes the LLM data (generated in October/November 2026) and the human written websites (last accessed November 2026) as excel files and the results as .png. An additional file links the human sources to its shortend names used in the heatmaps. 

#### Output Structure 
The output are structured in the follwing way:

Results 
- spatial signature (112 LLM KDE maps, 41 human KDE maps)
- semantic signature
  - LLM (18 cross_perspective_jaccard_index bar charts, 18 cross_perspective_cosine similarity heatmaps, 16 cross_configuration_cosine      similarity heatmaps)
  - human (1 jaccard index place names, 1 jaccard index named entities)
  - LLM - human (32 jaccard_index heatmaps (16 place names + 16 named entities), 16 cosine_similarity heatmaps)
  - human - human (1 cosine similarity heatmap)



