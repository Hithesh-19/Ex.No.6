
# EXPERIMENT NO: 6

## TITLE: AI-ASSISTED PROGRAMMING AND DEBUGGING

**DATE:** 05-12-2026
**REGISTER NO:** 212225040129

## AIM

To write and implement Python, C and Java programs using multiple AI tools to automate API interactions, identify and debug errors, optimize code, generate unit tests, analyse time complexity and compare manual coding with AI-assisted coding.

## AI TOOLS REQUIRED

1. ChatGPT
2. Google Gemini
3. Python IDLE / VS Code
4. GCC Compiler
5. Java JDK

## EXPLANATION

AI-assisted programming is the process of using Artificial Intelligence tools to generate, analyse, debug and optimize computer programs.

In this experiment, ChatGPT and Google Gemini are used as AI programming assistants. A programmer persona prompt is provided to generate code for a specific application.

The generated programs are implemented using Python, C and Java. The programs interact with an API to retrieve data and display the results.

The generated code is analysed for:
- Code quality and readability.
- Identification and correction of errors.
- Code optimization.
- Time and space complexity.
- Unit test generation.
- Comparison of outputs from different AI tools.

Finally, manual coding and AI-assisted coding are compared to understand the advantages and limitations of AI in software development.


<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/2f0bbd36-732e-4d3b-9d65-c4ac3a1a9815" />


## SELECTED APPLICATION

**Application Title:** API Data Retrieval and Display System

**Problem Statement:**

Develop a program that connects to an external REST API, retrieves data in JSON format, processes the response and displays the required information. AI tools are used to generate and debug the code in different programming languages.

## 1. PERSONA PATTERN PROMPT

"Act as an experienced software developer and programming expert. Develop a simple application that connects to a REST API, retrieves JSON data, handles errors and displays the output. Generate clean and optimized code using Python, C and Java. Explain the code, identify possible bugs, analyse time complexity and generate suitable unit test cases."

## 2. PYTHON PROGRAM

**Program: API Data Retrieval Using Python**

```python
import urllib.request
import json

def fetch_data():
    url = "https://jsonplaceholder.typicode.com/posts/1"

    try:
        response = urllib.request.urlopen(url)
        data = json.loads(response.read().decode())

        print("API Data Retrieved Successfully")
        print("ID:", data["id"])
        print("Title:", data["title"])

    except Exception as e:
        print("Error:", e)

fetch_data()
```

**Output:**

```text
API Data Retrieved Successfully
ID: 1
Title: sunt aut facere repellat provident
```

## 3. C PROGRAM

**Program: API Data Retrieval Using C**

```c
#include <stdio.h>
#include <curl/curl.h>

size_t write_data(void *ptr, size_t size,
                  size_t nmemb, void *stream)
{
    return fwrite(ptr, size, nmemb,
                  (FILE *)stream);
}

int main()
{
    CURL *curl;
    CURLcode result;

    curl_global_init(CURL_GLOBAL_DEFAULT);
    curl = curl_easy_init();

    if (curl)
    {
        curl_easy_setopt(curl, CURLOPT_URL,
        "https://jsonplaceholder.typicode.com/posts/1");

        curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION,
                         write_data);

        result = curl_easy_perform(curl);

        if (result != CURLE_OK)
        {
            printf("API Error: %s\n",
                   curl_easy_strerror(result));
        }

        curl_easy_cleanup(curl);
    }

    curl_global_cleanup();

    return 0;
}
```

**Compilation:**

```bash
gcc api.c -o api -lcurl
```

**Output:**

```text
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident",
  "body": "..."
}
```

## 4. JAVA PROGRAM

**Program: API Data Retrieval Using Java**

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class ApiExample {

    public static void main(String[] args) {

        try {
            HttpClient client =
                HttpClient.newHttpClient();

            HttpRequest request =
                HttpRequest.newBuilder()
                .uri(URI.create(
                "https://jsonplaceholder.typicode.com/posts/1"))
                .GET()
                .build();

            HttpResponse<String> response =
                client.send(request,
                HttpResponse.BodyHandlers.ofString());

            System.out.println("API Response:");
            System.out.println(response.body());

        } catch (Exception e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Output:**

```text
API Response:
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident",
  "body": "..."
}
```

## 5. DEBUGGING AND ERROR IDENTIFICATION

AI tools help identify errors in programs and suggest suitable corrections.

Common errors identified:

1. Incorrect API URL.
2. Network connection failure.
3. Missing library or dependency.
4. Incorrect JSON data handling.
5. Missing exception handling.
6. Incorrect variable declarations.

**Example of debugging:**

Incorrect Python code:

```python
data = {"name": "Student"}
print(data["age"])
```

Error:

```text
KeyError: 'age'
```

Corrected code:

```python
data = {"name": "Student"}
print(data.get("age", "Not Available"))
```

Correct Output:

```text
Not Available
```

## 6. CODE OPTIMIZATION

Code optimization improves the performance, readability and efficiency of a program.

The following optimization methods are used:

1. Removing unnecessary statements.
2. Using efficient data structures.
3. Avoiding repeated API requests.
4. Using exception handling.
5. Reusing functions and modules.
6. Reducing unnecessary computations.

## 7. TIME AND SPACE COMPLEXITY ANALYSIS

For the selected API retrieval application:

| Operation | Complexity |
|---|---|
| API Request | Depends on network response time |
| JSON Parsing | O(n) |
| Data Display | O(n) |
| Total Processing | O(n), excluding network latency |
| Space Complexity | O(n) |

Here, n represents the size of the received JSON response.

## 8. UNIT TEST CASES

| Test Case | Input / Condition | Expected Result |
|---|---|---|
| TC01 | Valid API URL | Data retrieved successfully |
| TC02 | Invalid API URL | Error message displayed |
| TC03 | No internet connection | Connection error handled |
| TC04 | Valid JSON response | JSON data displayed |
| TC05 | Missing JSON field | Default value displayed |

## 9. COMPARISON OF AI TOOLS

The same programming task is provided to ChatGPT and Google Gemini.

| Parameters | ChatGPT | Google Gemini |
|---|---|---|
| Code Generation | Generates code | Generates code |
| Code Readability | Easy to understand | Easy to understand |
| Error Detection | Identifies common errors | Identifies common errors |
| Code Optimization | Suggests improvements | Suggests improvements |
| Explanation | Provides step-by-step explanations | Provides explanations |
| Unit Testing | Generates test cases | Generates test cases |

The generated code should be executed and verified before deciding which tool performs better.

## 10. MANUAL CODING VS AI-ASSISTED CODING

| Parameters | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Development Time | More time required | Less time required |
| Code Generation | Written manually | Generated using AI |
| Debugging | Manual error identification | AI suggests corrections |
| Code Optimization | Developer performs optimization | AI suggests improvements |
| Learning | Improves programming skills | Helps understand programming concepts |
| Accuracy | Depends on programmer | Requires human verification |

## 11. CODE QUALITY ANALYSIS

The generated programs are evaluated based on the following parameters:

1. Correctness – Whether the program produces the expected output.
2. Readability – Whether the code is easy to understand.
3. Efficiency – Whether the program uses resources effectively.
4. Maintainability – Whether the code can be modified easily.
5. Error Handling – Whether the program handles unexpected errors.

AI-assisted programming reduces development time and helps programmers identify and correct common programming errors.

## 12. OBSERVATIONS

1. AI tools successfully generated programs in Python, C and Java.
2. AI-assisted programming reduced the time required for code development.
3. Debugging suggestions helped identify and correct common errors.
4. AI tools provided useful code optimization techniques.
5. Unit tests helped verify program functionality.
6. Different AI tools generated different coding approaches for the same problem.
7. Human verification was necessary to ensure code correctness and reliability.

## 13. ENGINEERING VALIDATION

The generated programs are validated by:

1. Compiling and executing the programs.
2. Checking API connectivity.
3. Verifying the received JSON response.
4. Testing invalid API requests.
5. Checking error-handling mechanisms.
6. Comparing outputs generated by different programming languages.
7. Verifying the generated unit test cases.

## CONCLUSION

In this experiment, AI-assisted programming and debugging were successfully performed using ChatGPT and Google Gemini. Programs were generated using Python, C and Java to interact with a REST API and retrieve JSON data. The generated code was analysed for errors, optimized and tested using suitable test cases. The comparison showed that AI-assisted programming can reduce development time, simplify debugging and improve code understanding. However, human verification is essential to ensure the correctness and reliability of the generated programs.

## RESULT

Thus, the experiment on AI-Assisted Programming and Debugging was successfully executed. Programs were generated using multiple AI tools in Python, C and Java, and their outputs were analysed, debugged and compared successfully.
