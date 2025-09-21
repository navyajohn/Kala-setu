**Kala Setu** - AI Co-pilot for Artisans(Prototype)
This repository contains the prototype submission for the Kala Setu project for the GenAI Exchange Hackathon.
**Project Vision**
Kala Setu is an AI-powered strategic partner designed to empower local Indian artisans. It bridges the gap between timeless cultural heritage and the modern digital marketplace by transforming a single product photo into a complete "Digital Brand-in-a-Box."
**About This Prototype**
The Python script (kala_setu_prototype.py) in this repository is a functional simulation of our core multi-agent workflow. It is designed to be easily runnable by the hackathon judges without requiring API keys or complex setup.
It demonstrates the three key agents at the heart of our solution:
The Art Critic Agent: Simulates visual analysis of the product image.
The Cultural Weaver Agent: Simulates research into the craft's history (from a curated knowledge base) and current market trends.
The Brand Strategist Agent: Simulates the synthesis of all data into a cohesive and powerful marketing kit.
**How to Run the Prototype**
Clone this repository or download the files.
Ensure you have Python 3 installed.
The file sample_artisan_product.jpg is a required placeholder for the script to run.
Open your terminal or command prompt in the project's root directory.
Execute the script using the command:
python kala_setu_prototype.py


**Expected Output**
After running, the script will print the status of each agent as it "works." Upon completion, it will generate a new file named marketing_kit_output.json.
This JSON file contains the final "Digital Brand-in-a-Box," filled with AI-generated content like:
A compelling product title and story.
Strategic marketing angles and target audience suggestions.
SEO-friendly tags.
Prompts that would be used to generate visual assets with an image-generation AI like Imagen.
This output file represents the tangible value that Kala Setu provides to an artisan from a single image upload.
