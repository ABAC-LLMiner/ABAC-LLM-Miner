# code

This file explains the main files of code used in our implementation. 

- **acl_tools**  
  - Evaluates ABAC rules over users, resources, and actions.  
  - **Behavior:** iterate all users × resources × actions, apply rules, deduplicate, write to file  

- **api_calls.py**  
  - Interfaces with the LLM to run mining using prepared prompts and return cleaned `rule(...)` lines.  
  - **Behavior:** sends prompts to the API, removes extraneous text, extracts valid rules, and logs outputs and errors.  

- **mining.py**  
  - Runs to generate prompts, call the LLM, and record results.  
  - **Behavior:** builds prompts, invokes API, captures responses, computes syntactic/semantic similarity, logs metrics, and repeats for multiple iterations.  

- **llm_main.py**  
  - Coordinates full experiments across different APIs and datasets.  
  - **Behavior:** parses config, launches mining runs, logs metadata, saves outputs, and organizes results into output and trace folders.  