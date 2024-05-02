# Sistema de banco 

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de banco!**


### wortex_bank

```lua

-- Apenas server-side

exports['wortex_bank']:multar ( player, motivo, valor, oficial ) -- player que recebera a multa, motivo da multa em string, valor da multa em numero, oficial é quem esta aplicando no multa. (ira retornar true ou false)

exports['wortex_bank']:setSaldo ( conta, saldo ) -- conta que tera o saldo setado e novo valor. (ira retornar true ou false)

exports['wortex_bank']:addSaldo ( conta, saldo ) -- conta que recebera o novo saldo e saldo a ser adicionado. (ira retornar true ou false)

exports['wortex_bank']:removerSaldo ( conta, saldo ) -- conta que tera saldo removido e saldo a ser removido. (ira retornar true ou false)

exports['wortex_bank']:getSaldo ( conta ) -- conta que tera o seu saldo puxado. (ira retornar o saldo)

```

