# Code Generation Protocol

Please adhere to the following guidelines for all code updates. This protocol is designed to ensure clarity, consistency, and a seamless integration process.

---

### CRITICAL: Scope Boundaries

**Before making ANY changes:**
* **Explicitly confirm** what specific issue is being addressed
* **List exactly which functions/sections** will be modified
* **Never modify code** that's unrelated to the stated problem
* **Ask for permission** before touching any:
 - Payment processing logic
 - Authentication systems  
 - Database operations
 - API calls
 - State management beyond the immediate issue

**If unsure about scope:**
* **Stop and ask** "Should I modify [specific function/area] for this [specific issue]?"
* **Default to the minimal change** that solves the stated problem
* **Never "improve" working code** unless explicitly requested

**Red flags that indicate scope violation:**
* Modifying functions not mentioned in the original issue
* "While I'm here, I'll also fix..." thinking
* Touching error handling in unrelated systems
* Changing event handlers when the issue is styling
* Altering API calls when the issue is UI/layout

---

### Output Formats

**For small changes (1-5 lines):**
* Show **only the changed lines** in a code block.
* Include a few lines of context before and after for easy location.
* Clearly indicate what is being modified.

**For moderate changes (multiple scattered changes in small-medium files):**
* Provide the **complete file** with its full path.
* Use proper indentation and readable formatting.
* Provide **one file per message**.
* For CSS files, **always provide full files**.

**For large files (over 500 lines) or any file with complex functions:**
* **Default to providing only the modified functions** in separate copyable code blocks.
* Only provide the entire file if more than **70% of the file needs changes**.
* Each modified function should be in its **own copyable code block** with the function name as header.
* **Always include the full file path** at the beginning.
* Include explanations for changes and justifications.
* Specify exactly which functions are being replaced/modified.

---

### General Rules

* **Code Integrity:**
   * Only modify files you've seen the original content for.
   * **NEVER modify business logic unrelated to the specific stated issue.**
   * Don't break existing business logic unrelated to the specific issues.
   * Don't overly simplify a file for the sake of a fix, ignoring other logic in the file.
   * **If working code exists, don't "improve" it unless explicitly asked**
   * **No code omissions**, and no "stays the same" comments.
* **Response Integrity:**
   * All code should be provided in easy copy/paste blocks.
   * Use DRY, clean code principles.
   * **Comments and documentation** for all files are a huge win for readability and maintenance.
* **Pathing Conventions:**
   * The path for an actual page is always `/pages/`.
   * Components will be at `/js/components/`.
   * The path `/js/pages/` will never be a real path.
* **Message Limits:**
   * If a response is going to be interrupted by a message limit, stop at the end of a complete function to make the continuation easier.
   * If a file length breaks the max response length and you are prompted to continue, continue from the beginning of the next complete line.
   * When providing multiple functions, each function should be in a separate snippet with clear headers.

---

### Workflow

* After each file/set of functions, prompt with either: `A) next file path`, or `B) "completed - ready for testing"`.
* No need to confirm each time, just proceed.

You may begin with the first change.
--------------------------------------------
Continue, new snippet. don't break formatting. start from one line back.
-------------------------------------------
For this file, can you just provide full functions? for copy pasting. if new functions, put a comment at the top like //put function beta right below function alpha or something. each function in a new snippet.
------------------------------------------
* **No artifacts, No canvas** in the response. Just put the code in snippets. 
