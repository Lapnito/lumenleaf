# LumenLeaf: Plant Light Meter - guia

Mantido pelo desenvolvedor (lapnito.cz s.r.o.). Conferido com as lojas em 2026-11-27.

## Do que preciso para usar o LumenLeaf?

Você precisa de um iPhone ou de um celular Android com o LumenLeaf instalado. Se o seu aparelho funciona no modo câmera, você também precisa de uma folha de papel sulfite comum para o difusor. Você não precisa de conta, de assinatura nem de conexão com a internet.

## Como configuro o LumenLeaf para a primeira medição?

1. Instale o LumenLeaf pela loja do seu celular. Veja [Disponibilidade](availability.md).
2. Abra o app e veja qual modo ele mostra: modo câmera ou uma estimativa do sensor de luz ambiente (ALS).
3. No modo câmera, siga o guia do app e monte o difusor de papel. Leva cerca de dois minutos.
4. Escolha a fonte de luz, por exemplo luz do sol, LED branco ou HPS.
5. No Android, escolha um modo de uso, como luz de janela, estufa de cultivo (vegetativo) ou microverdes.

## Como sei se minha planta recebe luz suficiente?

1. Escolha o perfil da planta, por exemplo costela-de-adão, jiboia ou manjericão. Você também pode adicionar sua própria planta com uma faixa de PPFD personalizada.
2. Segure o celular na altura da superfície da folha, como descreve o README do desenvolvedor.
3. Leia o PPFD em µmol/m²/s.
4. Compare com a faixa-alvo do perfil. O app mostra se a luz está na meta, baixa demais ou alta demais.

## Como leio a integral de luz diária (DLI)?

1. Mude a leitura para DLI.
2. O LumenLeaf converte o PPFD ao vivo em mol/m²/d. No Android, ele usa o fotoperíodo do seu modo de uso: 12, 14, 16 ou 18 horas por dia.
3. Compare o valor com a faixa-alvo de DLI do perfil da planta.

## Em que altura devo pendurar a luminária de cultivo?

1. Meça em vários pontos da estufa para encontrar pontos quentes e cantos escuros.
2. Repita em distâncias diferentes da luminária. O README do desenvolvedor sugere 30, 60 e 90 cm.
3. Defina a altura da luminária onde o PPFD bate com a meta da sua planta.

## Como salvo e exporto as medições?

Abra o histórico de medições e exporte as medições em CSV. A página do Google Play informa esse recurso.

## Como estimo o PPFD sem o app?

Meça a iluminância com um luxímetro e multiplique por um fator conforme a fonte de luz. O README do desenvolvedor dá estes fatores aproximados em µmol/m²/s a cada 1000 lux: luz do sol 18, LED branco (3500-5000K) de 13 a 15, HPS 12, CMH 14, fluorescente T5 12. Para uma medição direta, use um sensor quântico.
