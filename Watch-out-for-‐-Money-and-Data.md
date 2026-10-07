> Ukládání peněz: amount jako integer v haléřích (nebo numeric v Postgresu), nikdy float. Je to klasický bug u finančních appek.

> Částky v UI parsuj z řetězce, ne přes parseFloat. Uživatel napíše 12,50 (česká čárka), 1 250,00 nebo 1.250,00. Převod na haléře dělej v jedné helper funkci s testy. Math.round(x * 100) je past, např. 1.005 * 100 nevyjde přesně.

> Formátování přes Intl.NumberFormat, ne ručně. Počet desetinných míst se liší podle měny (JPY 0, CZK/EUR 2, KWD 3), takže “haléře” nejsou univerzálně ×100. Do schématu přidej znalost exponentu měny.

> Postgres bigint vrací driver jako string, a v JS se number ztrácí přesnost nad 2^53. Pro haléře obvykle stačí integer/number, ale ověř si, co vrací zvolený driver/ORM.

> Časová pásma a datum transakce. Transakce na “5. 3.” je den, ne okamžik. Ukládej jako date (bez času), jinak ti půlnoc a UTC posunou platbu do jiného dne či měsíce a rozbijí měsíční reporty.

> Víc měn = nesčítej je dohromady. Součty vždy po měnách, dokud nemáš vyřešený kurz (a datum kurzu).

> Smazání = soft delete? U financí se často hodí deleted_at, aby šlo smazání vrátit a reporty se zpětně neměnily.

