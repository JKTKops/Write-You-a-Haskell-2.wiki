Current Status of the project will be posted here between major commits.
Also see the `drafting` branch for in-progress commits 😄 

# Currently Done
- Frontend AST types
- Lexer v1
- Compiler Flags types

# In Progress
- Parser -- _not_ using megaparsec as custom token streams seem broken.
- Rolling custom error pretty-printer for parsec
- Lexer needs predicates to behave differently under certain flags, e.g. `-XMagicHash`