> Migrace vždy do gitu a nikdy ručně neměň produkční schéma.

> Unikátní omezení v DB, ne jen v kódu (např. unikátní e-mail, unikátní název kategorie na uživatele).

> Cizí klíče a ON DELETE si rozmysli předem (co se stane s transakcemi, když smažeš kategorii nebo uživatele).

> Indexy na (user_id, date), protože skoro každý dotaz filtruje podle uživatele a období.

> Transakce (DB transactions) u operací, které mění víc řádků najednou (např. přesun transakcí při mazání kategorie).

> Connection pooling: v serverless prostředí (Vercel) snadno vyčerpáš spojení. Používej pooler (Neon, Supabase pooler, PgBouncer).