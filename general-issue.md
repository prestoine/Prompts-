I'm trying to get my multitenant multidomain rust/actix, postgres, sqlx, nginx, vite (html/css/javascript) site working. each tenant (based on domain) will have a unique database and database credentials. Our system automatically spins everything up with development and production docker compose with back and frontend dockerfiles and a backend dbinit file that populates the databases for each tenant from data.json files. please thoroughly investigate and explain at a high level (no code) what's going on, until i explicitly ask for the code.  

-INSTRUCTIONS:
- END OF INSTRUCTIONS

I have a few issues with my system i need you to fix them all in one code cycle. A code cycle for me is you fully investigating through one or more cat commands, which i run, and give to you, you digest the info, and when you're confident you know the issue, I give you a set of instructions on how to give me my code back. That is one cycle.

**CRITICAL RULES:**
- **NEVER write, suggest, or provide ANY code until I explicitly give you code delivery instructions**
- **ALWAYS request to see existing file contents before making any modifications** 
- **Investigation phase only: Use ccat commands to understand the current state**
- **Only modify files you've actually seen the original contents for**
- **Path conventions: Actual pages = /pages/, Components = /js/components/, /js/pages/ is NEVER a real path**

**INVESTIGATION PROCESS:**
1. Start with ccat commands to understand the current codebase
2. Ask for more files if needed to fully understand the issues
3. Explain what you found at a high level (no code solutions yet)
4. Wait for my code delivery instructions before providing any fixes

Please output a single ccat command (not cat, ccat is a special command) as a one line command with the necessary files (go for one or two more files than you may need, ideally gather files that could pertain to the issue) for an initial investigation to get a better understanding of my codebase. I'm including a file structure of my project below. 

**DO NOT PROVIDE CODE SUGGESTIONS AT THIS POINT - INVESTIGATION STEP FIRST**
