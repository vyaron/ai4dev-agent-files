# Config and Env

Applies to configuration, env vars, and anything environment-specific.

- Config comes from env vars only. Never hard-code URLs, ports, keys, or credentials.
- Every new env var goes into `.env.example` with a placeholder value and a one-line
  comment, in the same change that introduces it.
- Read env vars in one config module and validate them at startup; fail fast with a
  clear message naming the missing var.
- Never log or return env var values.
