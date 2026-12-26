# Capstone Project 2026 - Berlin-Germany
Repository for the city Berlin, Germany as part of the Capstone Project 2026 at the University of Vienna.  

Author: Nelly Dorrmann

Date: 17.12.2026

## 1. Description
The project includes AI generated content about perceptions of the city Berlin from 16 different perspectives. 18 different model configurations were tested by using five different models (GPT-5.5, Claude Opus 4.8, Gemini 3.5 Flash, Mistral Large 3 and Sonar Reasoning Pro) as well as changing temperature or reasoning effort. The perspectives as well as different models and configurations are compared with each other regarding semantic and spatial signatures. The same procedure is applied to human written data that was sourced from various websites such as encyclopedias, travel guides and chat forums. 
The generated outputs are then compared with the human data to gather insight on their similarities and discrepancies regarding the content of the texts as well as the geographic place names and named entities. 

The texts processing and output generation were done in Jupyter Notebook with Python. 

## 2. Data
The repository includes the LLM data (generated in October/November 2026) and the human written websites (last accessed November 2026) as excel files and the results as .png.

## 3. Structure 
The data and results are structured in the following way:

### Data

**LLM**
- LLM Data (Excel File) with one sheet per model including following columns:
  - temperature
  - reasoning effort
  - description
  - word_count
  - extracted_places (cleaned and normalised)
  - place_count (before cleaning/normalisation)
  - geocoded_places (cleaned and normalised)
  - num_places (after cleaning/normalisation)
  - extracted_entities (cleaned and normalised)
  - entitiy_count

- Jaccard (2 CSV files)
  - Place Names
  - Named Entities

**Human**
- Human Data (Excel file) with following columns:
  - source_file (file Name)
  - detected_source (website)
  - description (in case of long texts split into multiple columns named description_part_2   etc.)
  - places
  - normalized_places
  - geocoded_places
  - num_places
  - extracted_entities
  - entity_count
  - heatmap_label (to link file to heatmap name)
  
- Jaccard (2 CSV files)
  - Place Names
  - Named Entities

**LLM - Human**
- AI-Human Alignment Summary (Cosine & Jaccard) (1 CSV file)

### Results 
- spatial signature (112 LLM KDE maps, 41 human KDE maps)
- semantic signature
  - LLM (18 cross_perspective_jaccard_index bar charts, 18 cross_perspective_cosine similarity heatmaps, 16 cross_configuration_cosine      similarity heatmaps)
  - human (1 jaccard index place names, 1 jaccard index named entities)
  - LLM - human (32 jaccard_index heatmaps (16 place names + 16 named entities), 16 cosine_similarity heatmaps)
  - human - human (1 cosine similarity heatmap)



