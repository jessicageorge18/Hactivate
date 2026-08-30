import hashlib
import time
import pandas as pd

DIFFICULTY = 4  
def calc_hash(index, timestamp, data, prev_hash, nonce):
    payload = f"{index}|{timestamp}|{data}|{prev_hash}|{nonce}"
    return hashlib.sha256(payload.encode()).hexdigest()


def mine_block(index, data, prev_hash, difficulty=DIFFICULTY):
    """Grind through nonces until the hash starts with `difficulty` zeros."""
    target = "0" * difficulty
    timestamp = time.strftime("%Y-%m-%d %H:%M:%S")
    nonce = 0
    h = calc_hash(index, timestamp, data, prev_hash, nonce)
    while not h.startswith(target):
        nonce += 1
        h = calc_hash(index, timestamp, data, prev_hash, nonce)
    return {
        "index": index,
        "timestamp": timestamp,
        "data": data,
        "prev_hash": prev_hash,
        "nonce": nonce,
        "hash": h,
        "difficulty": difficulty,
    }


def make_genesis_block():
    genesis_hash = calc_hash(0, "genesis", "Genesis Block", "0" * 64, 0)
    return {
        "index": 0,
        "timestamp": "genesis",
        "data": "Genesis Block",
        "prev_hash": "0" * 64,
        "nonce": 0,
        "hash": genesis_hash,
        "difficulty": 0,
    }


def build_chain(transactions, difficulty=DIFFICULTY):
    """transactions: list of strings, one per block to mine."""
    blocks = [make_genesis_block()]
    for i, tx in enumerate(transactions, start=1):
        prev_hash = blocks[-1]["hash"]
        print(f"Mining block {i}: {tx!r} ...")
        block = mine_block(i, tx, prev_hash, difficulty)
        print(f"  -> found hash {block['hash']} after {block['nonce']} tries")
        blocks.append(block)
    return pd.DataFrame(blocks)


def validate_chain(df):
    """Recompute every hash and check the prev_hash links. Returns a list
    of booleans, one per row, and prints a summary."""
    valid_flags = []
    target = lambda d: "0" * d if d else ""

    for i, row in df.iterrows():
        recomputed = calc_hash(
            row["index"], row["timestamp"], row["data"], row["prev_hash"], row["nonce"]
        )
        hash_ok = recomputed == row["hash"]
        pow_ok = row["hash"].startswith(target(row["difficulty"]))
        link_ok = True
        if i > 0:
            link_ok = row["prev_hash"] == df.loc[i - 1, "hash"]
        valid_flags.append(hash_ok and pow_ok and link_ok)

    df["valid"] = valid_flags
    overall = all(valid_flags)
    print("\nChain valid:" if overall else "\nCHAIN BROKEN:", overall)
    return df


# ---------------------------------------------------------------------------
# HTML export
# ---------------------------------------------------------------------------

def export_html(df, path="ledger.html"):
    def row_style(v):
        return "background-color:#e8f3ea;" if v else "background-color:#f8dede;"

    styled = (
        df.style
        .apply(lambda r: [row_style(r["valid"])] * len(r), axis=1)
        .format({"hash": lambda h: h[:16] + "…", "prev_hash": lambda h: h[:16] + "…"})
        .set_table_styles([
            {"selector": "th", "props": [
                ("font-family", "monospace"), ("background", "#1c2b3a"),
                ("color", "white"), ("padding", "8px 10px"), ("text-align", "left"),
            ]},
            {"selector": "td", "props": [
                ("font-family", "monospace"), ("font-size", "0.85em"),
                ("padding", "6px 10px"), ("border-bottom", "1px solid #ddd"),
            ]},
        ])
        .hide(axis="index")
    )

    table_html = styled.to_html()

    html = f"""<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>Fake Blockchain Ledger</title>
<style>
  body {{ font-family: sans-serif; background:#eef0e6; padding:2em; }}
  h1 {{ font-family: serif; }}
  .status {{ font-family: monospace; margin-bottom:1em; }}
</style></head>
<body>
  <h1>Fake Blockchain Ledger</h1>
  <p class="status">Difficulty: {DIFFICULTY} leading zero(s) &middot; Blocks: {len(df)}</p>
  {table_html}
</body></html>"""

    with open(path, "w") as f:
        f.write(html)
    print(f"\nWrote {path}")


def tamper_demo(df):
    """Modify block 1's data without re-mining, to show detection breaks it."""
    df = df.copy()
    if len(df) > 1:
        print("\n--- Tamper demo: editing block 1's data without re-mining ---")
        df.loc[1, "data"] = "Alice pays Bob 300 coins"  # forged!
        df = validate_chain(df)
    return df


# ---------------------------------------------------------------------------
# Run it
# ---------------------------------------------------------------------------

if __name__ == "__main__":
    transactions = [
        "Alice pays Bob 3 coins",
        "Bob pays Carol 1 coin",
        "Carol pays Dave 2 coins",
    ]

    chain_df = build_chain(transactions, difficulty=DIFFICULTY)
    chain_df = validate_chain(chain_df)
    print("\n", chain_df[["index", "data", "nonce", "valid"]].to_string(index=False))

    export_html(chain_df, "ledger.html")        

    tampered_df = tamper_demo(chain_df)
    export_html(tampered_df, "ledger_tampered.html")
