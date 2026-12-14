# sqlparser-walk

[![CI](https://github.com/connetto-rs/sqlparser-walk/actions/workflows/ci.yml/badge.svg)](https://github.com/connetto-rs/sqlparser-walk/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/connetto-rs/sqlparser-walk/graph/badge.svg)](https://codecov.io/gh/connetto-rs/sqlparser-walk)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/connetto-rs/sqlparser-walk/blob/main/LICENSE)
[![crates.io](https://img.shields.io/crates/v/sqlparser-walk.svg)](https://crates.io/crates/sqlparser-walk)
[![docs.rs](https://docs.rs/sqlparser-walk/badge.svg)](https://docs.rs/sqlparser-walk)

Walks a [`sqlparser`](https://docs.rs/sqlparser) syntax tree through one visitor type per traversal kind, so sqlparser's traversal compiles once for [`Visit`] and once for [`VisitMut`], in this crate, whatever visitor or break type walks it. Each generic `Visit::visit` call and `visit_*` helper compiles the whole traversal again for its visitor type, in every crate making the call. The crate is `no_std`, needing only `alloc`.

[`walk`] and [`walk_mut`] take any [`Visitor`] or [`VisitorMut`] and return the value its first breaking hook breaks with. [`walk_expressions`], [`walk_relations`], their `_mut` forms and [`walk_statements_mut`] hand each node to a closure. A walk starts from a sqlparser node type, or an `Option`, `Vec` or `Box` of one, each a [`Walk`] and a [`WalkMut`].

```rust
use core::ops::ControlFlow;

use sqlparser::{
    ast::{Expr, Visitor},
    dialect::GenericDialect,
    parser::Parser,
};
use sqlparser_walk::{walk, walk_relations};

let statements = Parser::parse_sql(
    &GenericDialect {},
    "SELECT * FROM a JOIN b ON a.x = b.x WHERE lower(a.y) = upper(b.y)",
)?;

let mut relations = Vec::new();
let flow = walk_relations(&statements, |relation| {
    relations.push(relation.to_string());
    ControlFlow::<()>::Continue(())
});
assert_eq!(flow, ControlFlow::Continue(()));
assert_eq!(relations, ["a", "b"]);

/// Breaks with the name of the first function call it meets.
struct FirstCall;

impl Visitor for FirstCall {
    type Break = String;

    fn pre_visit_expr(&mut self, expression: &Expr) -> ControlFlow<String> {
        match expression {
            Expr::Function(call) => ControlFlow::Break(call.name.to_string()),
            _ => ControlFlow::Continue(()),
        }
    }
}

assert_eq!(walk(&statements, &mut FirstCall), ControlFlow::Break("lower".to_owned()));
# Ok::<(), sqlparser::parser::ParserError>(())
```

A type of your own holding sqlparser nodes becomes a root by handing the erased visitor on to them, which keeps the traversal compiled in this crate.

```rust
use core::ops::ControlFlow;

use sqlparser::{
    ast::{Query, Statement, Visitor},
    dialect::GenericDialect,
    parser::Parser,
};
use sqlparser_walk::{Walk, walk_relations};

/// SQL a function body runs.
enum Embedded<'s> {
    Statement(&'s Statement),
    Expression(&'s Query),
}

impl Walk for Embedded<'_> {
    fn walk_erased(&self, visitor: &mut dyn Visitor<Break = ()>) -> ControlFlow<()> {
        match self {
            Self::Statement(statement) => statement.walk_erased(visitor),
            Self::Expression(query) => query.walk_erased(visitor),
        }
    }
}

let statements = Parser::parse_sql(&GenericDialect {}, "SELECT * FROM a; SELECT * FROM b")?;
let Statement::Query(query) = &statements[1] else { unreachable!() };
let embedded = vec![Embedded::Statement(&statements[0]), Embedded::Expression(query)];

let mut relations = Vec::new();
let flow = walk_relations(&embedded, |relation| {
    relations.push(relation.to_string());
    ControlFlow::<()>::Continue(())
});
assert_eq!(flow, ControlFlow::Continue(()));
assert_eq!(relations, ["a", "b"]);
# Ok::<(), sqlparser::parser::ParserError>(())
```

Copy this list into your `clippy.toml`, so clippy rejects every call that would compile the traversal again.

```toml
disallowed-methods = [
    { path = "sqlparser::ast::Visit::visit", reason = "use sqlparser_walk::walk, which compiles the traversal once" },
    { path = "sqlparser::ast::VisitMut::visit", reason = "use sqlparser_walk::walk_mut, which compiles the traversal once" },
    { path = "sqlparser::ast::visit_expressions", reason = "use sqlparser_walk::walk_expressions, which compiles the traversal once" },
    { path = "sqlparser::ast::visit_expressions_mut", reason = "use sqlparser_walk::walk_expressions_mut, which compiles the traversal once" },
    { path = "sqlparser::ast::visit_relations", reason = "use sqlparser_walk::walk_relations, which compiles the traversal once" },
    { path = "sqlparser::ast::visit_relations_mut", reason = "use sqlparser_walk::walk_relations_mut, which compiles the traversal once" },
    { path = "sqlparser::ast::visit_statements", reason = "use sqlparser_walk::walk, which compiles the traversal once" },
    { path = "sqlparser::ast::visit_statements_mut", reason = "use sqlparser_walk::walk_statements_mut, which compiles the traversal once" },
]
```
