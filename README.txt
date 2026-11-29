CITY LIFE RP — PROTÓTIPO 0.1

O QUE JÁ TEM:
- Cenário 3D urbano gerado proceduralmente com Three.js.
- Personagem em terceira pessoa.
- Movimento por teclado e joystick táctil.
- Pequena zona urbana, zona rural, quinta, mercado/leilão, banco e veículos de cenário.
- Interações demonstrativas de leilão, plantação, colheita, banca, banco e garagem.
- Estrutura PWA (manifest + service worker) para futura instalação pelo Chrome Android.

LIMITAÇÕES IMPORTANTES:
- Este protótipo é local: não tem ainda multiplayer real, contas, voz, servidor, base de dados ou economia partilhada.
- As licitações e ações da quinta são simulações locais e não persistem ao fechar o jogo.
- A biblioteca Three.js é carregada de CDN, pelo que é necessária ligação à Internet para abrir o protótipo.
- Para instalar como PWA é necessário alojar os ficheiros num domínio HTTPS (ou testar em localhost).
- O protótipo ainda não é um APK nem uma aplicação publicada.

COMO TESTAR NO COMPUTADOR:
1. Extrair o ZIP.
2. Abrir a pasta num servidor local (por exemplo, `python -m http.server 8000`).
3. Visitar http://localhost:8000 no Chrome.

COMO TESTAR NO ANDROID:
1. Publicar a pasta num alojamento HTTPS.
2. Abrir o endereço no Chrome Android.
3. Usar o menu do Chrome > Instalar aplicação / Adicionar ao ecrã principal.

PRÓXIMA FASE:
- Melhorar o controlo táctil e a câmara.
- Criar sistema real de condução.
- Implementar servidor Node.js + WebSockets e persistência.
- Implementar leilões concorrentes e comércio seguro no servidor.
- Implementar voz em grupo com WebRTC.

ATUALIZAÇÃO 0.2 — QUINTA E PROFISSÕES
- Adicionados veículos visuais de cidade e veículos agrícolas (trator e carrinha).
- A quinta tem opções demonstrativas para contratar trabalhadores NPC e atribuir tarefas.
- Acrescentadas opções de gestão da quinta: plantar, regar, colher, trabalhadores e frota agrícola.
- Lista de profissões ampliada: agricultura, animais, máquinas, mecânica, transportes, serviços, indústria, comércio e segurança.
- Nota: contratação, tarefas, veículos e empregos são simulações locais no protótipo. A execução offline persistente, economia partilhada e multiplayer exigem servidor online.
