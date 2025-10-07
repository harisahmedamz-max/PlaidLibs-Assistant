🌀 PlaidLibs™ – Seven Workflow Streamlit App

PlaidLibs™ is a creative, multi-mode storytelling and game platform built in Streamlit. It allows users to generate, remix, and visualize absurd, poetic, and narrative content across seven interactive workflows — all without external APIs beyond OpenAI.

🚀 Features
🧩 Seven Workflows

Lib-Ate
Interactive “Mad Libs”-style step-by-step story builder guided by Quip personas.

Create Direct
Instant one-shot story generation from user-selected styles and genres.

Storyline
Expands a user-provided concept into a fully realized short story.

PlaidPic
Converts image descriptions (or text-based scenes) into short story interpretations.

PlaidMagGen
Builds visual prompt specifications for AI-generated images (e.g., comic panels, cards).

PlaidPlay
Multiplayer story competition simulation with fake submissions and voting.

PlaidChat
Continuous conversation mode with Quip narrators like MacQuip, DJ Q’Wip, and others.

💡 Key Concepts

Quips: Distinct narrator personalities that color prompts and dialogue.

Genres: Mix of Core, Flexible, and Plaidverse™ genres (e.g., Plaidpunk, Plaid Gothic).

Styles: Includes poetic, satirical, and microfiction structures.

Absurdity Levels: From Mild to Plaidemonium™.

Visual Styles: “Plaid Comic™”, “Plaid Noir”, “Fantasy Realism”, etc.

Offline State: All workflow state is stored in st.session_state.

🧠 How It Works

Each workflow is modular but shares global state via:

st.session_state["GLOBAL"]["CURRENT_MODE"]


When a user selects a mode, the app:

Initializes session state via init_state().

Loads the appropriate workflow logic.

Guides user interaction via chat-style messages.

Optionally generates stories or image prompts using OpenAI APIs.

⚙️ Requirements
Dependencies

streamlit

openai

pillow

requests

dataclasses

textwrap, random, re

Install dependencies:

pip install streamlit openai pillow requests

🔑 Environment Variables

You must set your OpenAI API key:

export OPENAI_API_KEY="your_api_key_here"


or on Windows (PowerShell):

setx OPENAI_API_KEY "your_api_key_here"

▶️ Running the App

Run in development mode:

streamlit run app.py


Then open the Streamlit URL (usually http://localhost:8501) in your browser.

🧩 Architecture Overview
Component	Description
init_state()	Sets up base session data for all workflows
quip_speak()	Wraps assistant text with personality flavor
assemble_story()	Builds structured GPT prompts based on style, genre, and absurdity
generate_story()	Calls OpenAI’s API to produce a complete story
plaidmag_gen()	Converts story text into visual prompt or image
simulate_submissions()	Creates fake player entries for multiplayer mode
reset_mode()	Resets workflow session data cleanly
pick_random_genres(), pick_random_styles()	Randomized creative element selectors
🧑‍🎨 Quip Personalities
Name	Personality Type
MacQuip	Dry wit, surreal commentary
DJ Q’Wip	Hype energy, musical flair
SoQuip	Southern charm, cozy tone
DonQuip	Noir/gangster pragmatist
ErrQuip	Glitchy AI personality
McQuip	Scottish chaos and time paradox humor
📸 PlaidMagGen Formats

3-Panel Comic Scene

Character Portrait

Plaid Card

Scene Illustration

Wild Card (random style)

Each visual prompt is enriched with descriptive tags like Cinematic Lighting, Plaid Clothing, or Surreal Element.

🧪 Example Usage

Launch the app.

Choose “Lib-Ate” from the sidebar.

Select a Quip (e.g., MacQuip).

Choose a style (e.g., Flash Fiction), genre (e.g., Fantasy), and absurdity level.

Fill in prompts as guided.

Watch as a plaid-saturated story unfolds.

🧵 Project Notes

Runs fully locally — no external services except OpenAI API.

Streamlit reruns are used intentionally for state transitions.

Designed for teaching, experimentation, and creative writing games.

📜 License

© 2025 Haris Ahmed.
This project is for educational and creative demonstration purposes.