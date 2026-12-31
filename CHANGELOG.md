# Release notes

<!-- do not remove -->

## 0.0.28

### Bug Fixes

- Skip transient 409 and 425 responses when recording API calls ([#40](https://github.com/AnswerDotAI/cachy/pull/40)), thanks to [@jph00](https://github.com/jph00)


## 0.0.27

### Bug Fixes

- Prune streamed JSON when data: has no trailing space ([#39](https://github.com/AnswerDotAI/cachy/pull/39)), thanks to [@jph00](https://github.com/jph00)


## 0.0.26

### Bug Fixes

- Use the active cache for saved HTTP send methods ([#38](https://github.com/AnswerDotAI/cachy/pull/38)), thanks to [@jph00](https://github.com/jph00)


## 0.0.25

### Bug Fixes

- Distinguish HTTP methods during replay ([#37](https://github.com/AnswerDotAI/cachy/pull/37)), thanks to [@jph00](https://github.com/jph00)


## 0.0.24

### New Features

- Keep messages field in pruned response payloads by adding it to `resp_keep` ([#35](https://github.com/AnswerDotAI/cachy/issues/35))


## 0.0.23

### New Features

- Return unread streaming responses for cached and fresh stream requests, and read async request bodies before cache key generation ([#34](https://github.com/AnswerDotAI/cachy/issues/34))


## 0.0.22

### New Features

- Record 4xx responses, normalize `prompt_cache_key`, log miss key inputs via `CACHY_LOG`, hash binary bodies exactly, lock cache writes on dir ([#33](https://github.com/AnswerDotAI/cachy/issues/33))


## 0.0.21

### New Features

- Add `no_cachy` and cachy context managers for scoped control, and include the Accept header in the cache key ([#32](https://github.com/AnswerDotAI/cachy/issues/32))


## 0.0.20

### New Features

- `norm_pats` apply to the URL as well as the body ([#31](https://github.com/AnswerDotAI/cachy/pull/31)), thanks to [@jph00](https://github.com/jph00)


## 0.0.19

### New Features

- Add httpx2 support: patch httpx2 sync/async clients and return httpx2 responses from cache when installed ([#30](https://github.com/AnswerDotAI/cachy/issues/30))


## 0.0.18

### New Features

- Prune redundant response echo fields and normalize cached bodies; write cache sorted by response with replace instead of append ([#29](https://github.com/AnswerDotAI/cachy/issues/29))


## 0.0.17

### New Features

- Remove LiteLLM support and its aiohttp transport patch; switch tests to httpbingo and fastllm AsyncChat for tool calls ([#28](https://github.com/AnswerDotAI/cachy/issues/28))


## 0.0.16

### New Features

- Add requests library caching support, make `norm_pats` public ([#27](https://github.com/AnswerDotAI/cachy/issues/27))

### Bugs Squashed

- cachy not caching streamed responses ([#24](https://github.com/AnswerDotAI/cachy/issues/24))


## 0.0.13

### New Features

- Add aiohttp transport support and request body normalization for caching ([#26](https://github.com/AnswerDotAI/cachy/issues/26))


## 0.0.12

### New Features

- Refactor send logic into shared helpers, add file locking, and auto-locate cache file in enable_cachy ([#25](https://github.com/AnswerDotAI/cachy/issues/25))


## 0.0.11

### New Features

- Add chatgpt.com ([#23](https://github.com/AnswerDotAI/cachy/issues/23))


## 0.0.10

### New Features

- Add more domains ([#22](https://github.com/AnswerDotAI/cachy/issues/22))


## 0.0.9

### New Features

- Sort json payload for determinstic key ([#21](https://github.com/AnswerDotAI/cachy/pull/21)), thanks to [@KeremTurgutlu](https://github.com/KeremTurgutlu)


## 0.0.8

- Handle binary


## 0.0.7

### New Features

- Add debug logging to cache hits/misses and make `enable_cachy` idempotent ([#17](https://github.com/AnswerDotAI/cachy/issues/17))

### Bugs Squashed

- Rename package from cachy to pycachy to align with PyPI ([#16](https://github.com/AnswerDotAI/cachy/pull/16)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 0.0.6

### New Features

- Support allowlisted headers ([#11](https://github.com/AnswerDotAI/cachy/issues/11))


## 0.0.5

### New Features

- add multipart request support ([#10](https://github.com/AnswerDotAI/cachy/pull/10)), thanks to [@KeremTurgutlu](https://github.com/KeremTurgutlu), [@comhar](https://github.com/comhar)
- include full url in cache key ([#7](https://github.com/AnswerDotAI/cachy/pull/7)), thanks to [@decherd](https://github.com/decherd)
 
*Note: [#7](https://github.com/AnswerDotAI/cachy/pull/7) is a breaking change. If your project relies on cachy, delete your `cachy.jsonl`, run your notebooks and commit the new `cachy.jsonl`.*

## 0.0.4

### New Features

- add `disable_cachy` ([#4](https://github.com/AnswerDotAI/cachy/issues/4))


## 0.0.3

### New Features

- update docs


## 0.0.2

### New Features

- use host instead of full url when creating cache key ([#2](https://github.com/AnswerDotAI/cachy/pull/2)), thanks to [@comhar](https://github.com/comhar)


## 0.0.1

- Initial release
