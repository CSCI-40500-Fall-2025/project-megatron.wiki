# Enhancing Machine Learning (ML)

1. Completed task number 1.

2. The enhanced learning component now includes an AI-powered text generation feature. Instead of requiring the user to supply their own passage, the application accepts a short prompt and sends it to an LLM API via a POST request. The model returns a structured JSON response containing a fully generated paragraph. This paragraph is then fed directly into the existing WordDrop pipeline: NLP tagging, selective noun/verb extraction, translation, mixed-language reintegration, and vocabulary list creation. This enhances user experience because users no longer need to copy and paste in text but can now generate text that suits the prompt.

3. This enhancement differs from the previous deliverable because the previous version relied entirely on user-provided text. The ML functionality was limited to NLP tagging and translation. The new enhanced version introduces a new ML stage before the NLP pipeline. It adds generative AI to create learning material for itself. It adds accessibility for users who might not know what to input. 

4. In order to integrate the addition into our existing application, we had to create a new API endpoint that calls the LLM to generate the text based on the prompt. Then, on the front-end, we created a new textbox and button to allow users to enter the prompt for the paragraph generation, which happens after the button click. Challenges were managing asynchronous behavior between text generation and translation, especially with longer prompts that take longer to generate. And error handling the API JSON response.

