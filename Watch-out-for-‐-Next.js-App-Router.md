> Server actions jsou veřejné HTTP endpointy. Každá musí sama ověřit session a vlastnictví dat. Skrytí tlačítka v UI nic neřeší. Máš to v #8, tady jen zdůrazňuji.

> Nevracej z server components celé DB řádky do client components. Posílej jen to, co UI potřebuje (nikdy password_hash).

> Cache a revalidace: po mutaci nezapomeň revalidatePath/revalidateTag, jinak uvidíš stará data. Výchozí chování cache se mezi verzemi Next.js měnilo, ověř si ho v dokumentaci své verze.

> "use client" jen tam, kde je potřeba (formuláře, interakce). Zbytek nech serverový.

> Env proměnné: vše s prefixem NEXT_PUBLIC_ skončí v prohlížeči. Žádné secrets s tímto prefixem.