Readme...

# News Summarization Web App

### May 5th, 2025

**Author:** Spandana K (J01219454)

## Overview

For the cognitive disabled people reading long news articles is a real challenge. This project presents a **user-friendly, AI-powered web app** that automatically summarizes news content — so you get the *gist* without missing the *essence*.

-------------------

##  Features

*  **Extractive Summarization** using `spaCy` + `TF-IDF`
*  **Abstractive Summarization** using `Hugging Face`'s fine-tuned `BART` transformer
*  Paste text, upload `.txt` files, or load articles from the **CNN/DailyMail dataset**
*  Intelligently selects sentences with entities, causality, and numerical importance
*  Clean, emoji-enhanced `Streamlit` UI with:
  * Summary history
  * Downloadable results
  * Persistent interface experience
*  Hosted via `Ngrok` tunnel or `Localtunnel`

----------------------

## Technical Stack

| Layer           | Tools Used                                                                            |
| --------------- | ------------------------------------------------------------------------------------- |
| Extractive NLP  | `spaCy 3.7+`, `scikit-learn` (TF-IDF), `en_core_web_lg`                               |
| Abstractive NLP | `transformers==4.28.0`, `facebook/bart-base`                                          |
| Dataset         | [CNN/DailyMail on Hugging Face](https://huggingface.co/datasets/abisee/cnn_dailymail) |
| UI              | `Streamlit`, `Ngrok`, `Localtunnel`                                                   |
| Training        | `PyTorch`, `Google Colab`, `wandb.ai`                                                 |

-----------------------

##  Project Flow

1. **User inputs content** (text/file/news article)
2. **spaCy pipeline** extracts key content (entities, verbs, causality, numbers)
3. **TF-IDF ranks sentence importance**
4. **BART transformer** rewrites content into natural, human-like summaries
5. **Summary is displayed**, with options to download and track history

---------------------

##  Motivation

Long news articles can be a barrier to quick comprehension. This app was created to:

* Make news more digestible
* Compare extractive and abstractive techniques side-by-side
* Provide a fun, educational tool for anyone exploring NLP

-------------------

##  Setup Instructions

1. Clone the onedrive.
2. Running all the cells of the sourcecode.ipynb
3. Run the Streamlit app:
   streamlit run app.py
4. Expose your app using:
   using ngrok
   

-------------------

##  Links & Resources

*  Demo Notebook: [Google Colab](https://colab.research.google.com/drive/12di3bHrQsHfvQql-1L4o33Diu2Uotoux#scrollTo=TDIFxLt56zi1)
*  Dataset: https://huggingface.co/datasets/abisee/cnn_dailymail
*  Experiment Tracking: [WandB](https://wandb.ai/authorize)
* Ngrok for Tunnel(token for streamlit): https://dashboard.ngrok.com/get-started/your-authtoken

-------------------

##  Challenges Faced

*  Transitioned from TensorFlow to PyTorch for better summarization flexibility
*  Limited training data required careful tuning
*  RAM optimization for large inputs
*  Token and API refresh during deployment tunnels

-------------------

## References

* Shaik et al. (2023) – *spaCy vs NLTK for Summarization*
* Singh et al. (2019) – *Extractive Summarization Techniques*
* Harinatha et al. (2021) – *Evaluation Metrics in NLP*
* Rasheed et al. (2023), Gandhi et al. (2024) – *Transformer-Based Summarization*

-------------------

##  Thank You

Built with love, code, and a passion for making content easier to consume
Let’s summarize the world, one article at a time.

----------------------------------------------------------------------------------------------------------------------------------------


