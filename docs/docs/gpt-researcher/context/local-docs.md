# Local Documents

## Just Local Docs

You can instruct the Deep Research Engine to run research tasks based on your local documents. Currently supported file formats are: PDF, plain text, CSV, Excel, Markdown, PowerPoint, and Word documents.

Step 1: Add the env variable `DOC_PATH` pointing to the folder where your documents are located.

```bash
export DOC_PATH="./my-docs"
```

Step 2: 
 - If you're running the frontend app on localhost:8000, simply select "My Documents" from the "Report Source" Dropdown Options.
 - If you're running Deep Research Engine with the [PIP package](https://docs.tavily.com/docs/deep-research-engine/gptr/pip-package), pass the `report_source` argument as "local" when you instantiate the `GPTResearcher` class [code sample here](https://docs.docs.deep-research-engine/docs/deep-research-engine/context/tailored-research).

## Local Docs + Web (Hybrid)

![Deep Research Engine hybrid research](./img/gptr-hybrid.png)

Check out the blog post on [Hybrid Research](https://docs.docs.deep-research-engine/blog/gptr-hybrid) to learn more about how to combine local documents with web research.
```
