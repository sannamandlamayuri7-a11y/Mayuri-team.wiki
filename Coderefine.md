
client = OpenAI()

def coderefine(source_code):
    prompt = f"""
    You are a code refinement AI.
    Improve the following code for:
    - readability
    - performance
    - bug fixing
    Return only improved code.

    CODE:
    {source_code}
    """

    response = client.chat.completions.create(
        model="gpt-4.1-mini",
        messages=[{"role": "user", "content": prompt}],
        temperature=0
    )

    return response.choices[0].message.content


# Example usage
code = """
def sum_numbers(numbers):
    total = 0
    for n in numbers:
        total = total + n
    return total
"""

refined = coderefine(code)
print(refined)