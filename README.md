# Website classifier

Classify a list of public websites as aggregators, company websites or information resources. The script sends each URL to Jina Reader, then passes the returned content to an OpenAI model. The output labels are in Russian.

## Example

Put one URL per line in `files/sites.txt`. A missing scheme defaults to HTTPS.

```text
example.org
```

An example row in `files/results.txt` looks like this. The label depends on the page and the model.

```text
https://example.org,Информационный сайт
```

## Run

Use Python 3.11 in a virtual environment. From the project root, run `python -m pip install -r requirements.txt`.

1. Create a local `.env` file with `OPENAI_API_KEY`. Check the model configured in [main.py](main.py) and select a chat model available to your account.
2. Create the `files` directory and the input file shown above. Only include public URLs you can share with both services. API usage may incur charges.
3. Run `python main.py`. Each run replaces `files/results.txt`.

If a row says `Не удалось получить контент`, the fetch failed or returned empty content. If it says `Ошибка при классификации`, check the API error in the log.
