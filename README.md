# DexPaprika Rust SDK

> **Work in progress.** A typed Rust crate for the DexPaprika API is not published yet. Until it is, the REST API works from Rust with `reqwest` and `serde_json`, as shown below.

DexPaprika is onchain DEX data: token prices by contract address, liquidity pools and OHLCV candles across 35 blockchains. You can start without an API key.

## Quick start

Add the two crates:

```bash
cargo add reqwest --features blocking,json
cargo add serde_json
```

Fetch a token's price, liquidity and 24h volume (BONK on Solana here):

```rust
use serde_json::Value;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // BONK on Solana. Any token works: /networks/{network}/tokens/{address}
    let url = "https://api.dexpaprika.com/networks/solana/tokens/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263";

    let token: Value = reqwest::blocking::Client::new()
        .get(url)
        .header("User-Agent", "my-rust-app/0.1")
        .send()?
        .error_for_status()?
        .json()?;

    let summary = &token["summary"];
    println!("{} ({})", token["name"].as_str().unwrap_or("?"), token["symbol"].as_str().unwrap_or("?"));
    println!("price:      ${:.10}", summary["price_usd"].as_f64().unwrap_or(0.0));
    println!("liquidity:  ${:.0}", summary["liquidity_usd"].as_f64().unwrap_or(0.0));
    println!("24h volume: ${:.0}", summary["24h"]["volume_usd"].as_f64().unwrap_or(0.0));
    Ok(())
}
```

`cargo run` prints something like:

```
Bonk (Bonk)
price:      $0.0000021820
liquidity:  $624254
24h volume: $308066
```

## Higher limits

Requests without a key are rate limited per IP. A free key from [console.dexpaprika.com](https://console.dexpaprika.com) raises the limit; send it in the `Authorization` header, the key on its own. Plans and current limits: [dexpaprika.com/api/pricing](https://dexpaprika.com/api/pricing).

## Links

- API reference: https://docs.dexpaprika.com
- This endpoint: https://docs.dexpaprika.com/api-reference/tokens/get-a-tokens-latest-data-on-a-network
- Other SDKs: [Python](https://github.com/coinpaprika/dexpaprika-sdk-python), [TypeScript](https://github.com/coinpaprika/dexpaprika-sdk-ts), [Go](https://github.com/coinpaprika/dexpaprika-sdk-go), [PHP](https://github.com/coinpaprika/dexpaprika-sdk-php)

Want to help build the typed crate? Open an issue.

## More from CoinPaprika and DexPaprika

- MCP servers for AI assistants: [dexpaprika-mcp](https://github.com/coinpaprika/dexpaprika-mcp) for DEX data across 35 chains, [coinpaprika-mcp](https://github.com/coinpaprika/coinpaprika-mcp) for market data on 12,000+ coins
- Command line: [dexpaprika-cli](https://github.com/coinpaprika/dexpaprika-cli), [coinpaprika-cli](https://github.com/coinpaprika/coinpaprika-cli)
- DexPaprika SDKs: [Python](https://github.com/coinpaprika/dexpaprika-sdk-python), [TypeScript](https://github.com/coinpaprika/dexpaprika-sdk-ts), [Go](https://github.com/coinpaprika/dexpaprika-sdk-go), [PHP](https://github.com/coinpaprika/dexpaprika-sdk-php), Rust
- CoinPaprika clients: [Node.js](https://github.com/coinpaprika/coinpaprika-api-nodejs-client), [Python](https://github.com/coinpaprika/coinpaprika-api-python-client), [Go](https://github.com/coinpaprika/coinpaprika-api-go-client), [Swift](https://github.com/coinpaprika/coinpaprika-api-swift-client), [Kotlin](https://github.com/coinpaprika/coinpaprika-api-kotlin-client), [PHP](https://github.com/coinpaprika/coinpaprika-api-php-client)
- [Claude Code skills](https://github.com/coinpaprika/skills) for both APIs

If this project saves you time, a star on GitHub helps other developers find it.

## License

MIT
