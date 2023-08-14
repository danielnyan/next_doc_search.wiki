# Quick guide on using the ChatGPT API
## Deploying websites
Whenever you make a change to the repository, the website will be updated on Production if you push to main, or Preview if you push to any other branch. You can see the name of the branch you are working on by looking under the name of the repository  
![image](https://github.com/danielnyan/next_doc_search/assets/31792306/d9f43b7d-ce73-479a-b344-f00618e8ef89)

You may make changes by going to a file and clicking the pencil icon (Edit this file) directly. Alternatively, if you have a personal laptop, you may install GitHub Desktop to consolidate several edits before pushing them in one fell swoop. 

After you push a change, you may click on the tick or cross icon > Details > Visit to see the website. 
![image](https://github.com/danielnyan/next_doc_search/assets/31792306/8824dd21-0c3d-4ff2-a6b1-debb4eb5307c)
![image](https://github.com/danielnyan/next_doc_search/assets/31792306/ad50416b-ff5f-45ec-b85c-e097f579b6fc)

Regardless of whether you push to Production or Preview, the websites will currently point towards the live databases on Supabase.

## Default workflow
In the beginning of pages/api/vector-search.ts, this chunk of code will give you authorisation to call OpenAI's APIs
```ts
const openAiKey = process.env.OPENAI_KEY

const config = new Configuration({
  apiKey: openAiKey,
})
const openai = new OpenAIApi(config)
```
where process.env.OPENAI_KEY can only be found on the server side. In other words, you will need to test this on Vercel. If you want to perform offline testing using your own API key, replace openAiKey with your own key, encapsulated in double quotes ""

Now, the basic way of sending a message to get a response is as follows: 
```ts
const response_test = await openai.createChatCompletion({
  model: 'gpt-3.5-turbo',
  messages:[ {"role": "system", "content": prompt},{"role": "user", "content": sanitizedQuery}]
})
const data_test = await response_test.json()

const output_message = data_test.choices[0]["message"]["content"]
```
where `prompt` is the system message sent to the bot, and `santizedQuery` is the actual query. The plaintext response of ChatGPT can then be found in `output_message`, ready for further prompt chaining. 

In general, `messages` takes on the form [message1, message2, ..., messagen] to denote the prior conversation between the user and the AI, where each message contains a role and a content. The role takes on three values:  
1) System: This is the high level instructions given to the bot  
2) User: These are the user's instructions or inputs. They are given lower priority compared to system messages to mitigate prompt injection  
3) Assistant: These are the outputs from the AI

If you want to create a follow-up query, say, "Recommend me three follow-up questions that the user can ask", you may do the following: 
```ts
const follow_up_prompt = "Recommend me three short follow-up questions. The questions should be no longer than one line. Separate each question with a newline character."

const response_2 = await openai.createChatCompletion({
  model: 'gpt-3.5-turbo',
  messages:[ {"role": "system", "content": prompt},{"role": "user", "content": sanitizedQuery}, 
             {"role": "assistant", "content": output_message},{"role":"system", "content":follow_up_prompt}]
})
const data_2 = await response_test.json()

const follow_up_questions_raw = data_test.choices[0]["message"]["content"]
// Split by newline
const follow_up_questions = follow_up_questions_raw.split(/\r?\n/)
```

## Querying from the vector datastore
The following code queries the database to obtain the closest documents to the query
```ts
const embeddingResponse = await openai.createEmbedding({
      model: 'text-embedding-ada-002',
      input: sanitizedQuery.replaceAll('\n', ' '),
    })

    if (embeddingResponse.status !== 200) {
      await supabaseClient.from("queries").insert({timestamp: timestamp, query: query, 
                                                   error:`Failed to create embedding: ${JSON.stringify(embeddingResponse)}`})
      throw new ApplicationError('Failed to create embedding for question', embeddingResponse)
    }

    const {
      data: [{ embedding }],
    }: CreateEmbeddingResponse = await embeddingResponse.json()

const { error: matchError, data: pageSections } = await supabaseClient.rpc(
  'match_page_sections',
  {
    embedding,
    match_threshold: 0.78,
    match_count: 10,
    min_content_length: 50,
  }
)
```

pageSections will be an array of rows such that pageSections[0] obtains the first row, and pageSections[1] obtains the second row and so on. Assuming that you've assigned `let row = pageSections[0]`, you may obtain the attribute (say, content) using row.content. 

The attribute names in nods_page_section are id, page_id, content, token_count, heading, slug, similarity. The content will technically already contain the heading, but the headings are a good way to embed useful metadata about the content (e.g. the date, the source website, etc)

The headers can be identified by looking at pages/docs and looking out for segments starting with #, ## or ###. However, note that if the paragraph is selected, both the headers and the content will end up in row.content to eventually be passed into ChatGPT. 

The following code is in charge of consolidating the context to be passed into ChatGPT
```ts
// This initialises an empty string to be concatenated to. 
let contextText = ''

# This iterates through each of the pageSections
for (let i = 0; i < pageSections.length; i++) {
  // This gets the row
  const pageSection = pageSections[i]

  // This extracts out the content from the row, i.e. the entire document in plain text
  const content = pageSection.content
  // This trims whitespace, then concatenates them to the context text
  contextText += `${content.trim()}\n---\n`
}
```

## Logging
There is a database called `queries` which contains the following columns: timestamp (int), query, response, error, context, remarks. When performing testing, you may concatenate all the remarks you want to output before putting it as an entry into a database. 

Alternatively, instead of using `queries`, you may choose to create a new database. To do so, go to the Supabase console at https://app.supabase.com/projects > danielnyan's Org > All Projects > ema-jamie-sun > Table Editor > New Table

Whichever table you use, assuming that you've already set up your Supabase client as follows (this is already done): 
```ts
const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL
const supabaseServiceKey = process.env.SUPABASE_SERVICE_ROLE_KEY
const supabaseClient = createClient(supabaseUrl, supabaseServiceKey)
```

The generic syntax for inserting a row into a table is as follows: 
```ts
await supabaseClient.from("tablename").insert({
  // This is the primary key. The timestamp is already recorded above somewhere in the code
  timestamp: timestamp, 
  col1: val1, 
  col2: val2, // etc
})
```