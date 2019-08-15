Current Status of the project will be posted here between major commits.
Also see the `drafting` branch for in-progress commits 😄

Updates are currently slow as I'm attempting to deal with burnout before school starts again 🙂 

# Currently Done
- Frontend AST types
- Lexer v1
- Compiler Flags types
- Rolling custom error pretty-printer for parsec
- Most of the core parser

# In Progress
- Parser -- _not_ using megaparsec as custom token streams seem broken.
- Lexer needs predicates to behave differently under certain flags, e.g. `-XMagicHash`