# algo_avengers_description.py
# Prints a short repo description for "AlgoAvengers" (<= 350 characters)

repo_name = "AlgoAvengers"
description = (
    "**AlgoAvengers** would sound like a squad of coders turned superheroes, "
    "wielding algorithms as their powers. It’s fast, bold, and heroic—fighting digital "
    "crime with logic and code. The name sparks teamwork, justice, and innovation, "
    "like a coding league assembled to protect cyberspace."
)

def get_description(name: str, text: str) -> str:
    """Return the full description and validate length (<= 350 chars)."""
    full = text
    if len(full) > 350:
        raise ValueError(f"Description too long ({len(full)} chars). Must be <= 350.")
    return full

if __name__ == "__main__":
    print(get_description(repo_name, description))
    print(f"\n(characters: {len(description)})")
