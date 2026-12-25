**resq_ai > config**

# Module: config

## Contents

**Structs**

- [`AiConfig`](#aiconfig) - AI configuration.

**Functions**

- [`load_config`](#load_config) - Load config with cascade: env vars -> ~/.resq/ai.toml -> .resq/ai.toml.
- [`load_config_for`](#load_config_for) - Load config as [`load_config`] does, for `provider` if one is given.

---

## resq_ai::config::AiConfig

*Struct*

AI configuration.

**Fields:**
- `provider: crate::provider::Provider` - Selected provider.
- `model: String` - Model identifier.
- `base_url: Option<String>` - Base URL override.
- `max_tokens: u32` - Max tokens in response.
- `timeout_secs: u64` - HTTP request timeout in seconds.

**Methods:**

- `fn api_key(self: &Self) -> &str` - Access the API key.

**Trait Implementations:**

- **Debug**
  - `fn fmt(self: &Self, f: & mut fmt::Formatter) -> fmt::Result`



## resq_ai::config::load_config

*Function*

Load config with cascade: env vars -> ~/.resq/ai.toml -> .resq/ai.toml.

# Errors

Returns an error if no API key is found for the selected provider.

```rust
fn load_config() -> anyhow::Result<AiConfig>
```



## resq_ai::config::load_config_for

*Function*

Load config as [`load_config`] does, for `provider` if one is given.

The selected provider uses its own API key. A model configured for another
provider is ignored.

# Errors

Returns an error if no API key is found for the selected provider, or if the
base URL was set for another provider, which must not get this one's key.

```rust
fn load_config_for(provider: Option<crate::provider::Provider>) -> anyhow::Result<AiConfig>
```



