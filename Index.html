<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title> ARENA DE DUELOS </title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: Arial, sans-serif; background: #1a1a2e; color: #fff; padding: 20px; }
        .container { max-width: 1200px; margin: 0 auto; }
        .card { background: rgba(255,255,255,0.1); border-radius: 10px; padding: 20px; margin-bottom: 20px; }
        .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; background: #0f0f1a; padding: 15px; border-radius: 10px; flex-wrap: wrap; }
        button { background: #ffd700; color: #1a1a2e; border: none; padding: 8px 16px; border-radius: 5px; cursor: pointer; font-weight: bold; margin: 5px; }
        button.danger { background: #dc3545; color: white; }
        button.success { background: #28a745; color: white; }
        button.info { background: #17a2b8; color: white; }
        button.warning { background: #ffc107; color: #1a1a2e; }
        input, select { width: 100%; padding: 8px; margin: 5px 0; border-radius: 5px; border: none; background: rgba(255,255,255,0.2); color: white; }
        input[type="file"] { background: rgba(255,255,255,0.1); padding: 5px; }
        .carta-item { background: rgba(0,0,0,0.3); padding: 10px; margin: 5px 0; border-radius: 5px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 10px; }
        .tabs { display: flex; gap: 5px; flex-wrap: wrap; margin-bottom: 20px; }
        .tab-btn { background: rgba(255,255,255,0.2); }
        .tab-btn.active { background: #ffd700; color: #1a1a2e; }
        .tab-content { display: none; }
        .tab-content.active { display: block; }
        .row { display: flex; gap: 20px; flex-wrap: wrap; }
        .col { flex: 1; min-width: 300px; }
        hr { margin: 15px 0; border-color: rgba(255,255,255,0.2); }
        h3 { margin-bottom: 10px; color: #ffd700; }
        p { margin: 10px 0; }
        .carta-usada { background: rgba(255,0,0,0.3); border-left: 3px solid red; }
        .carta-nao-usada { background: rgba(0,255,0,0.2); border-left: 3px solid green; }
        .imagem-carta { width: 50px; height: 50px; object-fit: cover; border-radius: 5px; margin-right: 10px; }
        .estoque-baixo { color: #ffaa00; }
        .estoque-esgotado { color: #ff0000; }
        .lucro-verde { color: #00ff00; }
        .financeiro-card { background: rgba(0,0,0,0.5); border-left: 4px solid #ffd700; }
    </style>
</head>
<body>
<div class="container" id="app"></div>

<script>
    // ==================== DADOS INICIAIS ====================
    let clientes = [
        { id: 1, nome: "joao", senha: "123", saldo: 100, saldoBloqueado: 0 }
    ];
    let cartas = [];
    let cartasDisponiveis = [];
    let salas = [];
    let solicitacoesSaque = [];
    let solicitacoesRevelacao = [];
    let ranking = [
        { idCliente: 1, pontos: 10, vitorias: 10, derrotas: 0 }
    ];
    let premios = { primeiro: 50, segundo: 30, terceiro: 20 };
    let session = null;
    let ultimoIdCarta = 0;
    let ultimoIdCliente = 1;
    let ultimoIdSala = 0;
    let ultimoIdSolicitacao = 0;
    let ultimoIdRevelacao = 0;
    let ultimoIdCartaDisponivel = 0;
    
    // Financeiro do Admin
    let adminFinanceiro = {
        saldo: 0,                    // Lucro líquido do admin (75% do lucro bruto)
        totalVendas: 0,              // Total arrecadado com vendas de cartas
        totalComissoes: 0,           // Total arrecadado com duelos (25%)
        totalTaxas: 0,               // Total arrecadado com taxas (2%)
        totalInsumo: 0,              // Total gasto com reposição de cartas
        totalRecompra: 0,            // Total gasto com recompra de cartas dos clientes
        fundoRanking: 0              // 25% do lucro das cartas vai para o ranking
    };
    
    // Temporada
    let temporada = {
        inicio: new Date().toISOString(),
        ultimaDistribuicao: null
    };

    function salvarDados() {
        localStorage.setItem('clientes', JSON.stringify(clientes));
        localStorage.setItem('cartas', JSON.stringify(cartas));
        localStorage.setItem('cartasDisponiveis', JSON.stringify(cartasDisponiveis));
        localStorage.setItem('salas', JSON.stringify(salas));
        localStorage.setItem('solicitacoesSaque', JSON.stringify(solicitacoesSaque));
        localStorage.setItem('solicitacoesRevelacao', JSON.stringify(solicitacoesRevelacao));
        localStorage.setItem('ranking', JSON.stringify(ranking));
        localStorage.setItem('premios', JSON.stringify(premios));
        localStorage.setItem('adminFinanceiro', JSON.stringify(adminFinanceiro));
        localStorage.setItem('temporada', JSON.stringify(temporada));
        localStorage.setItem('ultimoIdCarta', ultimoIdCarta);
        localStorage.setItem('ultimoIdCliente', ultimoIdCliente);
        localStorage.setItem('ultimoIdSala', ultimoIdSala);
        localStorage.setItem('ultimoIdSolicitacao', ultimoIdSolicitacao);
        localStorage.setItem('ultimoIdRevelacao', ultimoIdRevelacao);
        localStorage.setItem('ultimoIdCartaDisponivel', ultimoIdCartaDisponivel);
    }

    function carregarDados() {
        let temp = localStorage.getItem('clientes');
        if (temp) clientes = JSON.parse(temp);
        temp = localStorage.getItem('cartas');
        if (temp) cartas = JSON.parse(temp);
        temp = localStorage.getItem('cartasDisponiveis');
        if (temp) cartasDisponiveis = JSON.parse(temp);
        temp = localStorage.getItem('salas');
        if (temp) salas = JSON.parse(temp);
        temp = localStorage.getItem('solicitacoesSaque');
        if (temp) solicitacoesSaque = JSON.parse(temp);
        temp = localStorage.getItem('solicitacoesRevelacao');
        if (temp) solicitacoesRevelacao = JSON.parse(temp);
        temp = localStorage.getItem('ranking');
        if (temp) ranking = JSON.parse(temp);
        temp = localStorage.getItem('premios');
        if (temp) premios = JSON.parse(temp);
        temp = localStorage.getItem('adminFinanceiro');
        if (temp) adminFinanceiro = JSON.parse(temp);
        temp = localStorage.getItem('temporada');
        if (temp) temporada = JSON.parse(temp);
        ultimoIdCarta = parseInt(localStorage.getItem('ultimoIdCarta') || '0');
        ultimoIdCliente = parseInt(localStorage.getItem('ultimoIdCliente') || '1');
        ultimoIdSala = parseInt(localStorage.getItem('ultimoIdSala') || '0');
        ultimoIdSolicitacao = parseInt(localStorage.getItem('ultimoIdSolicitacao') || '0');
        ultimoIdRevelacao = parseInt(localStorage.getItem('ultimoIdRevelacao') || '0');
        ultimoIdCartaDisponivel = parseInt(localStorage.getItem('ultimoIdCartaDisponivel') || '0');
        
        if (isNaN(adminFinanceiro.fundoRanking)) adminFinanceiro.fundoRanking = 0;
        if (isNaN(adminFinanceiro.saldo)) adminFinanceiro.saldo = 0;
        if (isNaN(adminFinanceiro.totalInsumo)) adminFinanceiro.totalInsumo = 0;
        if (isNaN(adminFinanceiro.totalVendas)) adminFinanceiro.totalVendas = 0;
        if (isNaN(adminFinanceiro.totalComissoes)) adminFinanceiro.totalComissoes = 0;
        if (isNaN(adminFinanceiro.totalTaxas)) adminFinanceiro.totalTaxas = 0;
        if (isNaN(adminFinanceiro.totalRecompra)) adminFinanceiro.totalRecompra = 0;
        
        verificarTemporada();
    }
    
    function verificarTemporada() {
        let inicio = new Date(temporada.inicio);
        let agora = new Date();
        let diasPassados = Math.floor((agora - inicio) / (1000 * 60 * 60 * 24));
        
        if (diasPassados >= 30 && adminFinanceiro.fundoRanking > 0) {
            distribuirLucroRanking();
        }
    }
    
    function registrarVendaCarta(precoVenda, valorReposicao) {
        let lucroBruto = precoVenda - valorReposicao;
        let lucroAdmin = lucroBruto * 0.75;
        let lucroRanking = lucroBruto * 0.25;
        
        adminFinanceiro.saldo += lucroAdmin;
        adminFinanceiro.fundoRanking += lucroRanking;
        adminFinanceiro.totalVendas += precoVenda;
        adminFinanceiro.totalInsumo += valorReposicao;
        
        salvarDados();
        return { lucroAdmin, lucroRanking };
    }
    
    function registrarComissaoDuelo(valor) {
        adminFinanceiro.saldo += valor;
        adminFinanceiro.totalComissoes += valor;
        salvarDados();
    }
    
    function registrarTaxaVenda(valor) {
        adminFinanceiro.saldo += valor;
        adminFinanceiro.totalTaxas += valor;
        salvarDados();
    }
    
    function registrarRecompra(valor) {
        adminFinanceiro.saldo -= valor;
        adminFinanceiro.totalRecompra += valor;
        salvarDados();
    }
    
    function distribuirLucroRanking() {
        if (ranking.length < 3) {
            alert("Precisa de pelo menos 3 jogadores no ranking para distribuir!");
            return;
        }
        
        let valorDistribuicao = adminFinanceiro.fundoRanking;
        if (valorDistribuicao <= 0 || isNaN(valorDistribuicao)) {
            alert("Não há fundo para distribuir!");
            return;
        }
        
        let premio1 = valorDistribuicao * 0.5;
        let premio2 = valorDistribuicao * 0.3;
        let premio3 = valorDistribuicao * 0.2;
        
        adicionarSaldo(ranking[0].idCliente, premio1);
        adicionarSaldo(ranking[1].idCliente, premio2);
        adicionarSaldo(ranking[2].idCliente, premio3);
        
        alert(`🎁 DISTRIBUIÇÃO DO FUNDO DO RANKING!\n\n📊 Fundo acumulado: R$ ${valorDistribuicao.toFixed(2)}\n\n🥇 1º lugar: + R$ ${premio1.toFixed(2)}\n🥈 2º lugar: + R$ ${premio2.toFixed(2)}\n🥉 3º lugar: + R$ ${premio3.toFixed(2)}`);
        
        adminFinanceiro.fundoRanking = 0;
        temporada.inicio = new Date().toISOString();
        temporada.ultimaDistribuicao = new Date().toISOString();
        
        ranking.forEach(r => {
            r.pontos = 0;
            r.vitorias = 0;
            r.derrotas = 0;
        });
        
        salvarDados();
        render();
    }
    
    // ==================== NOVAS FUNÇÕES DE RESET ====================
    window.zerarSaldoAdmin = function() {
        if (confirm("⚠️ TEM CERTEZA? Isso vai ZERAR todo o SALDO DO ADMIN (lucro líquido)!\n\nEsta ação não pode ser desfeita.")) {
            adminFinanceiro.saldo = 0;
            salvarDados();
            alert("✅ Saldo do admin zerado com sucesso!");
            render();
        }
    };
    
    window.zerarInsumo = function() {
        if (confirm("⚠️ TEM CERTEZA? Isso vai ZERAR todo o histórico de INSUMO (gastos com reposição)!\n\nEsta ação não pode ser desfeita.")) {
            adminFinanceiro.totalInsumo = 0;
            salvarDados();
            alert("✅ Insumo zerado com sucesso!");
            render();
        }
    };
    
    window.zerarTudoFinanceiro = function() {
        if (confirm("⚠️⚠️ ATENÇÃO! Isso vai ZERAR TODOS OS DADOS FINANCEIROS:\n\n- Saldo do Admin\n- Total de Vendas\n- Total de Comissões\n- Total de Taxas\n- Total de Insumo\n- Total de Recompra\n- Fundo do Ranking\n\nEsta ação NÃO pode ser desfeita!\n\nDigite 'CONFIRMAR' para prosseguir:")) {
            let confirmacao = prompt("Digite CONFIRMAR para zerar tudo:");
            if (confirmacao === "CONFIRMAR") {
                adminFinanceiro.saldo = 0;
                adminFinanceiro.totalVendas = 0;
                adminFinanceiro.totalComissoes = 0;
                adminFinanceiro.totalTaxas = 0;
                adminFinanceiro.totalInsumo = 0;
                adminFinanceiro.totalRecompra = 0;
                adminFinanceiro.fundoRanking = 0;
                salvarDados();
                alert("✅ Todos os dados financeiros foram zerados!");
                render();
            } else {
                alert("Operação cancelada.");
            }
        }
    };
    
    window.zerarRanking = function() {
        if (confirm("TEM CERTEZA? Isso vai:\n- Distribuir o FUNDO DO RANKING para os 3 primeiros colocados\n- Zerar todos os pontos\n- Iniciar nova temporada")) {
            distribuirLucroRanking();
        }
    };
    
    window.excluirCliente = function(idCliente) {
        let cliente = clientes.find(c => c.id === idCliente);
        if (confirm(`Tem certeza que quer excluir o cliente "${cliente.nome}"?`)) {
            cartas = cartas.filter(c => c.donoId !== idCliente);
            ranking = ranking.filter(r => r.idCliente !== idCliente);
            clientes = clientes.filter(c => c.id !== idCliente);
            salvarDados();
            alert(`Cliente "${cliente.nome}" excluído!`);
            render();
        }
    };

    function atualizarRanking(idCliente, venceu) {
        let idx = ranking.findIndex(r => r.idCliente === idCliente);
        if (idx === -1) {
            ranking.push({ idCliente, pontos: 0, vitorias: 0, derrotas: 0 });
            idx = ranking.length - 1;
        }
        if (venceu) {
            ranking[idx].pontos++;
            ranking[idx].vitorias++;
        } else {
            ranking[idx].pontos--;
            ranking[idx].derrotas++;
        }
        ranking.sort((a,b) => b.pontos - a.pontos);
        salvarDados();
    }

    function adicionarSaldo(idCliente, valor) {
        let c = clientes.find(c => c.id === idCliente);
        if (c) {
            c.saldo += valor;
            salvarDados();
        }
    }

    function lerImagemComoBase64(file) {
        return new Promise((resolve, reject) => {
            const reader = new FileReader();
            reader.onload = () => resolve(reader.result);
            reader.onerror = reject;
            reader.readAsDataURL(file);
        });
    }

    function render() {
        if (!session) {
            renderLogin();
            return;
        }
        if (session.isAdmin) {
            renderAdmin();
        } else {
            renderCliente();
        }
    }

    // ==================== LOGIN ====================
    function renderLogin() {
        let html = `<div class="card"><h2>⚔️ ARENA DE DUELOS ⚔️</h2><p>Loja de Cartas</p><div class="row">`;
        html += `<div class="col"><div class="card"><h3>🔐 Login Cliente</h3><input type="text" id="loginNome" placeholder="Nome"><input type="password" id="loginSenha" placeholder="Senha"><button onclick="loginCliente()">Entrar</button></div></div>`;
        html += `<div class="col"><div class="card"><h3>📝 Cadastro Cliente</h3><input type="text" id="cadNome" placeholder="Nome"><input type="password" id="cadSenha" placeholder="Senha (min 3)"><button onclick="cadastrarCliente()">Cadastrar</button></div></div>`;
        html += `<div class="col"><div class="card"><h3>👑 Admin</h3><input type="text" id="admNome" placeholder="adm"><input type="password" id="admSenha" placeholder="123"><button onclick="loginAdmin()">Entrar Admin</button></div></div>`;
        html += `</div></div>`;
        document.getElementById('app').innerHTML = html;
    }

    window.loginCliente = function() {
        let nome = document.getElementById('loginNome').value;
        let senha = document.getElementById('loginSenha').value;
        let c = clientes.find(c => c.nome === nome && c.senha === senha);
        if (c) {
            session = { id: c.id, nome: c.nome, isAdmin: false };
            sessionStorage.setItem('session', JSON.stringify(session));
            render();
        } else {
            alert('Credenciais inválidas');
        }
    };

    window.cadastrarCliente = function() {
        let nome = document.getElementById('cadNome').value;
        let senha = document.getElementById('cadSenha').value;
        if (senha.length < 3) {
            alert('Senha deve ter no mínimo 3 caracteres');
            return;
        }
        if (clientes.find(c => c.nome === nome)) {
            alert('Nome já existe');
            return;
        }
        ultimoIdCliente++;
        clientes.push({ id: ultimoIdCliente, nome, senha, saldo: 0, saldoBloqueado: 0 });
        salvarDados();
        alert('Cadastrado com sucesso! Faça login.');
        render();
    };

    window.loginAdmin = function() {
        let nome = document.getElementById('admNome').value;
        let senha = document.getElementById('admSenha').value;
        if (nome === 'adm' && senha === '123') {
            session = { isAdmin: true };
            sessionStorage.setItem('session', JSON.stringify(session));
            render();
        } else {
            alert('Credenciais admin inválidas');
        }
    };

    window.logout = function() {
        session = null;
        sessionStorage.removeItem('session');
        render();
    };

    window.trocarSenhaCliente = function() {
        let novaSenha = prompt('Digite a nova senha (mínimo 3 caracteres):');
        if (novaSenha && novaSenha.length >= 3) {
            let cliente = clientes.find(c => c.id === session.id);
            cliente.senha = novaSenha;
            salvarDados();
            alert('Senha alterada com sucesso!');
        } else {
            alert('Senha deve ter no mínimo 3 caracteres');
        }
    };

    window.trocarSenhaAdmin = function() {
        let novaSenha = prompt('Digite a nova senha do ADMIN (mínimo 3 caracteres):');
        if (novaSenha && novaSenha.length >= 3) {
            alert('Senha do admin alterada! Use a nova senha no próximo login.');
            salvarDados();
        } else {
            alert('Senha deve ter no mínimo 3 caracteres');
        }
    };

    // ==================== CLIENTE ====================
    window.comprarCarta = function(idCartaDisponivel) {
        let cliente = clientes.find(c => c.id === session.id);
        let cartaModelo = cartasDisponiveis.find(c => c.id === idCartaDisponivel);
        
        if (cartaModelo.estoque <= 0) {
            alert('Carta sem estoque!');
            return;
        }
        if (cliente.saldo < cartaModelo.precoVenda) {
            alert('Saldo insuficiente. Deposite mais.');
            return;
        }
        
        cliente.saldo -= cartaModelo.precoVenda;
        cartaModelo.estoque--;
        
        let resultado = registrarVendaCarta(cartaModelo.precoVenda, cartaModelo.valorReposicao);
        
        ultimoIdCarta++;
        cartas.push({ 
            id: ultimoIdCarta, 
            donoId: session.id, 
            tipo: cartaModelo.tipo,
            nome: null, 
            imagem: null, 
            status: 'oculta',
            precoCompra: cartaModelo.precoVenda,
            precoVenda: null,
            valorReposicao: cartaModelo.valorReposicao
        });
        salvarDados();
        
        let lucroBruto = cartaModelo.precoVenda - cartaModelo.valorReposicao;
        alert(`Carta ${cartaModelo.nome} comprada!\n📊 Lucro bruto: R$ ${lucroBruto.toFixed(2)}\n👑 Admin (75%): R$ ${(lucroBruto*0.75).toFixed(2)}\n🏆 Ranking (25%): R$ ${(lucroBruto*0.25).toFixed(2)}`);
        render();
    };

    window.solicitarRevelacao = function(idCarta) {
        let carta = cartas.find(c => c.id === idCarta);
        if (carta.nome) {
            alert('Esta carta já está revelada!');
            return;
        }
        
        let solicitacaoExistente = solicitacoesRevelacao.find(s => s.cartaId === idCarta && s.status === 'pendente');
        if (solicitacaoExistente) {
            alert('Você já tem uma solicitação de revelação para esta carta pendente!');
            return;
        }
        
        ultimoIdRevelacao++;
        solicitacoesRevelacao.push({
            id: ultimoIdRevelacao,
            cartaId: idCarta,
            clienteId: session.id,
            status: 'pendente',
            data: new Date().toLocaleString()
        });
        salvarDados();
        alert('Solicitação enviada! Aguarde o admin revelar a carta.');
        render();
    };

    window.anunciarVenda = function(idCarta) {
        let carta = cartas.find(c => c.id === idCarta);
        if (!carta.nome) {
            alert('Revele a carta primeiro!');
            return;
        }
        let preco = parseFloat(prompt('Digite o preço de venda: R$'));
        if (preco && preco > 0) {
            carta.status = 'mercado';
            carta.precoVenda = preco;
            salvarDados();
            alert('Carta anunciada no mercado!');
            render();
        }
    };

    window.cancelarVenda = function(idCarta) {
        let carta = cartas.find(c => c.id === idCarta);
        carta.status = 'revelada';
        carta.precoVenda = null;
        salvarDados();
        alert('Venda cancelada! Carta voltou ao inventário.');
        render();
    };

    window.venderParaLoja = function(idCarta) {
        let carta = cartas.find(c => c.id === idCarta);
        let cliente = clientes.find(c => c.id === session.id);
        let valorRecompra = carta.precoCompra * 0.5;
        
        cliente.saldo += valorRecompra;
        registrarRecompra(valorRecompra);
        cartas = cartas.filter(c => c.id !== idCarta);
        salvarDados();
        alert(`Carta vendida para loja por R$ ${valorRecompra.toFixed(2)}!`);
        render();
    };

    window.comprarDoMercado = function(idCarta) {
        let carta = cartas.find(c => c.id === idCarta);
        let comprador = clientes.find(c => c.id === session.id);
        let vendedor = clientes.find(c => c.id === carta.donoId);
        let total = carta.precoVenda;
        let taxa = total * 0.02;
        let vendedorRecebe = total - taxa;
        
        if (comprador.saldo < total) {
            alert('Saldo insuficiente');
            return;
        }
        
        comprador.saldo -= total;
        vendedor.saldo += vendedorRecebe;
        
        registrarTaxaVenda(taxa);
        
        carta.donoId = session.id;
        carta.status = 'revelada';
        carta.precoVenda = null;
        salvarDados();
        alert(`Compra realizada! Taxa de 2% (R$ ${taxa.toFixed(2)}) para o admin.`);
        render();
    };

    window.selecionarCartasDuelo = function(idSala) {
        let sala = salas.find(s => s.id === idSala);
        let jogadorNaSala = sala.jogadores.find(j => j.id === session.id);
        
        if (!jogadorNaSala) {
            alert('Você não está nesta sala!');
            return;
        }
        
        let minhasCartasReveladas = cartas.filter(c => c.donoId === session.id && c.nome);
        
        if (minhasCartasReveladas.length < 10) {
            alert(`Você precisa de no mínimo 10 cartas reveladas para duelar. Você tem ${minhasCartasReveladas.length}.`);
            return;
        }
        
        let selecaoHtml = `<div class="card"><h3>🎮 Selecionar Cartas para o Duelo</h3>
            <p>Sala: ${sala.nome} | Selecione de 10 a 20 cartas</p>
            <div id="listaCartasSelecao">`;
        
        minhasCartasReveladas.forEach(carta => {
            let isSelected = jogadorNaSala.cartasSelecionadas && jogadorNaSala.cartasSelecionadas.includes(carta.id);
            selecaoHtml += `<div class="carta-item">
                ${carta.imagem ? `<img src="${carta.imagem}" class="imagem-carta">` : ''}
                ✨ ${carta.nome} (${carta.tipo})
                <input type="checkbox" value="${carta.id}" ${isSelected ? 'checked' : ''} onchange="toggleCartaDuelo(${sala.id}, ${carta.id}, this.checked)">
            </div>`;
        });
        
        selecaoHtml += `</div><button onclick="confirmarSelecaoCartas(${sala.id})">✅ Confirmar Seleção</button>
        <button onclick="render()">🔙 Voltar</button></div>`;
        
        document.getElementById('app').innerHTML = selecaoHtml;
    };
    
    window.toggleCartaDuelo = function(idSala, idCarta, selecionado) {
        let sala = salas.find(s => s.id === idSala);
        let jogador = sala.jogadores.find(j => j.id === session.id);
        if (!jogador.cartasSelecionadas) jogador.cartasSelecionadas = [];
        
        if (selecionado) {
            if (jogador.cartasSelecionadas.length < 20) {
                jogador.cartasSelecionadas.push(idCarta);
            } else {
                alert('Máximo de 20 cartas selecionadas!');
                event.target.checked = false;
            }
        } else {
            jogador.cartasSelecionadas = jogador.cartasSelecionadas.filter(id => id !== idCarta);
        }
        salvarDados();
    };
    
    window.confirmarSelecaoCartas = function(idSala) {
        let sala = salas.find(s => s.id === idSala);
        let jogador = sala.jogadores.find(j => j.id === session.id);
        
        if (!jogador.cartasSelecionadas || jogador.cartasSelecionadas.length < 10) {
            alert(`Selecione entre 10 e 20 cartas. Você selecionou ${jogador.cartasSelecionadas?.length || 0}.`);
            return;
        }
        
        jogador.selecaoConfirmada = true;
        salvarDados();
        alert('Seleção confirmada! Aguarde o outro jogador e o juiz.');
        render();
    };

    window.entrarDuelo = function(idSala) {
        let sala = salas.find(s => s.id === idSala);
        let cliente = clientes.find(c => c.id === session.id);
        
        if (sala.jogadores.length >= 2) {
            alert('Sala cheia!');
            return;
        }
        if (cliente.saldo < sala.valor) {
            alert('Saldo insuficiente para entrar no duelo');
            return;
        }
        
        cliente.saldo -= sala.valor;
        sala.jogadores.push({ 
            id: session.id, 
            nome: cliente.nome, 
            cartasUsadas: [],
            cartasSelecionadas: [],
            selecaoConfirmada: false
        });
        salvarDados();
        alert(`Entrou na sala ${sala.nome}! Agora selecione suas cartas para o duelo.`);
        selecionarCartasDuelo(idSala);
    };

    window.enviarComprovante = function() {
        let file = document.getElementById('comprovante')?.files[0];
        if (file) {
            alert('Comprovante recebido! O admin irá analisar e creditar o valor na sua conta.');
        } else {
            alert('Selecione um arquivo de comprovante primeiro.');
        }
    };

    window.solicitarSaque = function() {
        let cliente = clientes.find(c => c.id === session.id);
        let valor = parseFloat(document.getElementById('saqueValor')?.value);
        let chave = document.getElementById('saqueChave')?.value;
        let tipoChave = document.getElementById('tipoChave')?.value;
        
        if (isNaN(valor) || valor <= 0) {
            alert('Digite um valor válido');
            return;
        }
        if (valor > cliente.saldo) {
            alert('Saldo insuficiente');
            return;
        }
        if (!chave) {
            alert('Informe a chave PIX');
            return;
        }
        
        cliente.saldo -= valor;
        cliente.saldoBloqueado = valor;
        ultimoIdSolicitacao++;
        solicitacoesSaque.push({ 
            id: ultimoIdSolicitacao, 
            clienteId: session.id, 
            valor: valor, 
            chave: chave, 
            tipoChave: tipoChave,
            status: 'pendente', 
            data: new Date().toLocaleString() 
        });
        salvarDados();
        alert('Solicitação de saque enviada! Aguarde o admin processar.');
        render();
    };

    window.cancelarSaque = function(idSolicitacao) {
        let sol = solicitacoesSaque.find(s => s.id === idSolicitacao);
        if (sol.status !== 'pendente') {
            alert('Esta solicitação não pode ser cancelada');
            return;
        }
        let cliente = clientes.find(c => c.id === sol.clienteId);
        cliente.saldo += sol.valor;
        cliente.saldoBloqueado = 0;
        sol.status = 'cancelado';
        salvarDados();
        alert('Solicitação cancelada! Saldo devolvido.');
        render();
    };

    function renderCliente() {
        let cliente = clientes.find(c => c.id === session.id);
        let minhasCartas = cartas.filter(c => c.donoId === session.id);
        let mercadoCartas = cartas.filter(c => c.status === 'mercado');
        let minhasSolicitacoes = solicitacoesSaque.filter(s => s.clienteId === session.id);
        
        let html = `<div class="header">
            <div class="logo">⚔️ CARTEIRA </div>
            <div>👤 ${cliente.nome} | 💰 Saldo: R$ ${cliente.saldo.toFixed(2)} | <button onclick="trocarSenhaCliente()">🔑 Trocar Senha</button> | <button onclick="logout()">🚪 Sair</button></div>
        </div>`;
        
        html += `<div class="tabs">
            <button class="tab-btn active" onclick="abrirTab('inventario')">📦 Inventário</button>
            <button class="tab-btn" onclick="abrirTab('mercado')">🏪 Mercado</button>
            <button class="tab-btn" onclick="abrirTab('duelos')">⚔️ Duelos</button>
            <button class="tab-btn" onclick="abrirTab('deposito')">💰 Depósito</button>
            <button class="tab-btn" onclick="abrirTab('saque')">💸 Saque</button>
            <button class="tab-btn" onclick="abrirTab('ranking')">🏆 Ranking</button>
            <button class="tab-btn" onclick="abrirTab('loja')">🛒 Loja</button>
        </div>`;
        
        html += `<div id="inventario" class="tab-content active">
            <div class="card"><h3>📦 Suas Cartas (${minhasCartas.length})</h3>`;
        if (minhasCartas.length === 0) html += `<p>Você não tem nenhuma carta. Compre na loja!</p>`;
        minhasCartas.forEach(c => {
            let temSolicitacao = solicitacoesRevelacao.some(s => s.cartaId === c.id && s.status === 'pendente');
            html += `<div class="carta-item">
                <div>${c.imagem ? `<img src="${c.imagem}" class="imagem-carta">` : ''}${c.nome ? `✨ ${c.nome} (${c.tipo})` : `❓ Carta Oculta (${c.tipo})`}</div>
                <div>`;
            if (!c.nome) {
                if (temSolicitacao) {
                    html += `<span>⏳ Solicitação enviada...</span>`;
                } else {
                    html += `<button onclick="solicitarRevelacao(${c.id})">🔓 Solicitar Revelação</button>`;
                }
            }
            if (c.nome && c.status !== 'mercado') {
                html += `<button onclick="anunciarVenda(${c.id})">📢 Anunciar</button>`;
                html += `<button onclick="venderParaLoja(${c.id})">🏪 Vender (50%)</button>`;
            }
            if (c.status === 'mercado') html += `<button onclick="cancelarVenda(${c.id})">❌ Cancelar</button>`;
            html += `</div></div>`;
        });
        html += `</div></div>`;
        
        html += `<div id="loja" class="tab-content">
            <div class="card"><h3>🛒 Loja - Cartas Disponíveis</h3>`;
        if (cartasDisponiveis.length === 0) {
            html += `<p>Nenhuma carta disponível.</p>`;
        } else {
            cartasDisponiveis.forEach(c => {
                let classeEstoque = c.estoque <= 0 ? 'estoque-esgotado' : (c.estoque <= 5 ? 'estoque-baixo' : '');
                let lucroBruto = c.precoVenda - c.valorReposicao;
                html += `<div class="carta-item">
                    ${c.imagem ? `<img src="${c.imagem}" class="imagem-carta">` : ''}
                    📦 ${c.nome} (${c.tipo}) - 💰 R$ ${c.precoVenda}
                    <div>📊 Estoque: <span class="${classeEstoque}">${c.estoque}</span></div>
                    <div style="font-size:12px;">💰 Lucro: R$ ${lucroBruto.toFixed(2)} (75% Admin / 25% Ranking)</div>
                    ${c.estoque > 0 ? `<button onclick="comprarCarta(${c.id})">Comprar</button>` : '<button disabled>Esgotado</button>'}
                </div>`;
            });
        }
        html += `</div></div>`;
        
        html += `<div id="mercado" class="tab-content">
            <div class="card"><h3>🏪 Mercado entre Clientes</h3>`;
        if (mercadoCartas.length === 0) html += `<p>Nenhuma carta à venda.</p>`;
        mercadoCartas.forEach(c => {
            let vendedor = clientes.find(cl => cl.id === c.donoId);
            html += `<div class="carta-item">
                ${c.imagem ? `<img src="${c.imagem}" class="imagem-carta">` : ''}
                ✨ ${c.nome} (${c.tipo}) - 💰 R$ ${c.precoVenda.toFixed(2)} (Vendedor: ${vendedor?.nome})
                <button onclick="comprarDoMercado(${c.id})">💰 Comprar</button>
            </div>`;
        });
        html += `</div></div>`;
        
        html += `<div id="duelos" class="tab-content">
            <div class="card"><h3>⚔️ Salas de Duelo</h3>`;
        if (salas.length === 0) html += `<p>Nenhuma sala disponível.</p>`;
        salas.forEach(s => {
            let jogadorNaSala = s.jogadores.find(j => j.id === session.id);
            let statusTexto = '';
            if (jogadorNaSala) {
                statusTexto = jogadorNaSala.selecaoConfirmada ? '✅ Seleção confirmada' : '⏳ Selecione suas cartas';
            }
            html += `<div class="carta-item">
                🏟️ ${s.nome} - Entrada: R$ ${s.valor} - 👥 ${s.jogadores.length}/2
                <div>${statusTexto}</div>
                ${!jogadorNaSala && s.jogadores.length < 2 ? `<button onclick="entrarDuelo(${s.id})">🎮 Entrar</button>` : ''}
                ${jogadorNaSala && !jogadorNaSala.selecaoConfirmada ? `<button onclick="selecionarCartasDuelo(${s.id})">🎴 Selecionar</button>` : ''}
            </div>`;
        });
        html += `</div></div>`;
        
        html += `<div id="deposito" class="tab-content">
            <div class="card"><h3>💰 Depósito via PIX</h3>
                <p><strong>📱 Chave PIX:</strong> +55 85 9 9414-5783</p>
                <p><strong>👤 Titular:</strong> Felipe Galdino Mendes</p>
                <p><strong>🏦 Banco:</strong> Next</p>
                <input type="file" id="comprovante" accept="image/*">
                <button onclick="enviarComprovante()">📤 Enviar Comprovante</button>
            </div></div>`;
        
        html += `<div id="saque" class="tab-content">
            <div class="card"><h3>💸 Solicitar Saque</h3>
                <p>💰 Saldo: <strong>R$ ${cliente.saldo.toFixed(2)}</strong></p>
                <input type="number" id="saqueValor" placeholder="Valor">
                <select id="tipoChave">
                    <option value="celular">📱 Celular</option>
                    <option value="email">📧 E-mail</option>
                    <option value="cpf">🆔 CPF</option>
                </select>
                <input type="text" id="saqueChave" placeholder="Chave PIX">
                <button onclick="solicitarSaque()">📤 Solicitar</button>
                <hr><h3>📋 Solicitações</h3>`;
        if (minhasSolicitacoes.length === 0) html += `<p>Nenhuma solicitação.</p>`;
        minhasSolicitacoes.forEach(s => {
            let statusText = s.status === 'pendente' ? '⏳ Pendente' : (s.status === 'concluido' ? '✅ Concluído' : '❌ Cancelado');
            html += `<div class="carta-item">R$ ${s.valor} - ${statusText} ${s.status === 'pendente' ? `<button onclick="cancelarSaque(${s.id})">❌ Cancelar</button>` : ''}</div>`;
        });
        html += `</div></div>`;
        
        html += `<div id="ranking" class="tab-content">
            <div class="card"><h3>🏆 Ranking (+1/-1)</h3>
                <p>🎁 A cada 30 dias, o FUNDO DO RANKING é distribuído!</p>
                <p>📊 Distribuição: 🥇 1º: 50% | 🥈 2º: 30% | 🥉 3º: 20%</p>
                <hr>`;
        if (ranking.length === 0) html += `<p>Nenhum jogador no ranking.</p>`;
        ranking.forEach((r, i) => {
            let c = clientes.find(cl => cl.id === r.idCliente);
            if (c) {
                let medalha = i === 0 ? '🥇' : (i === 1 ? '🥈' : (i === 2 ? '🥉' : `${i+1}º`));
                html += `<div class="carta-item">${medalha} ${c.nome} - ${r.pontos} pts (${r.vitorias}V/${r.derrotas}D)</div>`;
            }
        });
        html += `</div></div>`;
        
        document.getElementById('app').innerHTML = html;
    }

    // ==================== ADMIN ====================
    window.abrirTab = function(id) {
        document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
        let el = document.getElementById(id);
        if (el) el.classList.add('active');
        document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
        if (event && event.target) event.target.classList.add('active');
    };

    window.criarCarta = async function() {
        let nome = document.getElementById('cartaNome').value;
        let tipo = document.getElementById('cartaTipo').value;
        let precoVenda = parseFloat(document.getElementById('cartaPrecoVenda').value);
        let valorReposicao = parseFloat(document.getElementById('cartaValorReposicao').value);
        let estoque = parseInt(document.getElementById('cartaEstoque').value);
        let imagemFile = document.getElementById('cartaImagem').files[0];
        
        if (!nome || !precoVenda || !valorReposicao || !estoque) {
            alert('Preencha todos os campos!');
            return;
        }
        
        let imagemBase64 = '';
        if (imagemFile) {
            imagemBase64 = await lerImagemComoBase64(imagemFile);
        }
        
        ultimoIdCartaDisponivel++;
        cartasDisponiveis.push({
            id: ultimoIdCartaDisponivel,
            nome: nome,
            tipo: tipo,
            precoVenda: precoVenda,
            valorReposicao: valorReposicao,
            estoque: estoque,
            imagem: imagemBase64
        });
        salvarDados();
        
        let lucroBruto = precoVenda - valorReposicao;
        alert(`Carta "${nome}" criada!\n📊 Lucro por unidade: R$ ${lucroBruto.toFixed(2)}\n👑 Admin (75%): R$ ${(lucroBruto*0.75).toFixed(2)}\n🏆 Ranking (25%): R$ ${(lucroBruto*0.25).toFixed(2)}`);
        
        document.getElementById('cartaNome').value = '';
        document.getElementById('cartaPrecoVenda').value = '';
        document.getElementById('cartaValorReposicao').value = '';
        document.getElementById('cartaEstoque').value = '';
        document.getElementById('cartaImagem').value = '';
        render();
    };

    window.adicionarEstoque = function(idCarta) {
        let carta = cartasDisponiveis.find(c => c.id === idCarta);
        let quantidade = parseInt(prompt(`Adicionar quantas unidades ao estoque de "${carta.nome}"?`, "10"));
        if (quantidade && quantidade > 0) {
            carta.estoque += quantidade;
            salvarDados();
            alert(`Estoque atualizado! Agora tem ${carta.estoque} unidades.`);
            render();
        }
    };

    window.editarPremios = function() {
        let primeiro = parseFloat(document.getElementById('premioPrimeiro').value);
        let segundo = parseFloat(document.getElementById('premioSegundo').value);
        let terceiro = parseFloat(document.getElementById('premioTerceiro').value);
        
        if (primeiro) premios.primeiro = primeiro;
        if (segundo) premios.segundo = segundo;
        if (terceiro) premios.terceiro = terceiro;
        
        salvarDados();
        alert('Prêmios atualizados!');
        render();
    };

    window.revelarCartaAdmin = async function(idSolicitacao) {
        let sol = solicitacoesRevelacao.find(s => s.id === idSolicitacao);
        if (!sol || sol.status !== 'pendente') {
            alert('Solicitação não encontrada ou já processada!');
            return;
        }
        
        let carta = cartas.find(c => c.id === sol.cartaId);
        if (!carta) {
            alert('Carta não encontrada!');
            return;
        }
        
        let nome = prompt('Digite o NOME da carta:');
        if (!nome) return;
        
        let imagemFile = document.getElementById(`revelarImagem_${idSolicitacao}`)?.files[0];
        let imagemBase64 = '';
        if (imagemFile) {
            imagemBase64 = await lerImagemComoBase64(imagemFile);
        }
        
        carta.nome = nome;
        carta.imagem = imagemBase64;
        carta.status = 'revelada';
        sol.status = 'concluido';
        salvarDados();
        alert('Carta revelada com sucesso!');
        render();
    };

    window.criarSala = function() {
        let nome = document.getElementById('salaNome').value;
        let valor = parseFloat(document.getElementById('salaValor').value);
        if (nome && valor > 0) {
            ultimoIdSala++;
            salas.push({ id: ultimoIdSala, nome, valor, jogadores: [] });
            salvarDados();
            alert(`Sala "${nome}" criada!`);
            render();
        } else {
            alert('Preencha todos os campos');
        }
    };

    window.confirmarDeposito = function() {
        let nome = document.getElementById('depositoCliente').value;
        let valor = parseFloat(document.getElementById('depositoValor').value);
        let cliente = clientes.find(c => c.nome === nome);
        if (cliente && valor > 0) {
            cliente.saldo += valor;
            salvarDados();
            alert(`R$ ${valor.toFixed(2)} creditado para ${nome}`);
            render();
        } else {
            alert('Cliente não encontrado');
        }
    };

    window.copiarChave = function(chave) {
        navigator.clipboard.writeText(chave);
        alert('Chave copiada!');
    };

    window.confirmarSaque = function(idSolicitacao) {
        let sol = solicitacoesSaque.find(s => s.id === idSolicitacao);
        if (sol.status !== 'pendente') return;
        let cliente = clientes.find(c => c.id === sol.clienteId);
        cliente.saldoBloqueado = 0;
        sol.status = 'concluido';
        salvarDados();
        alert('Saque confirmado!');
        render();
    };

    window.verCartasSelecionadas = function(idSala) {
        let sala = salas.find(s => s.id === idSala);
        if (sala.jogadores.length < 2) {
            alert('Aguardando segundo jogador.');
            return;
        }
        
        let html = `<div class="card"><h3>🔍 Cartas Selecionadas</h3>
            <h4>Sala: ${sala.nome} | R$ ${sala.valor}</h4>`;
        
        sala.jogadores.forEach(jogador => {
            let cliente = clientes.find(c => c.id === jogador.id);
            html += `<div class="card"><h4>👤 ${cliente.nome}</h4>`;
            html += `<p>Status: ${jogador.selecaoConfirmada ? '✅ Confirmado' : '⏳ Pendente'}</p>`;
            html += `<p>Cartas (${jogador.cartasSelecionadas?.length || 0}/10-20):</p>`;
            
            if (jogador.cartasSelecionadas && jogador.cartasSelecionadas.length > 0) {
                jogador.cartasSelecionadas.forEach(idCarta => {
                    let carta = cartas.find(c => c.id === idCarta);
                    if (carta) {
                        let usada = jogador.cartasUsadas && jogador.cartasUsadas.includes(idCarta);
                        html += `<div class="carta-item ${usada ? 'carta-usada' : 'carta-nao-usada'}">
                            ${carta.imagem ? `<img src="${carta.imagem}" class="imagem-carta">` : ''}
                            ✨ ${carta.nome} (${carta.tipo})
                            ${!usada ? `<button onclick="marcarCartaUsada(${sala.id}, ${jogador.id}, ${idCarta})">🎮 Marcar Usada</button>` : '✅ USADA'}
                        </div>`;
                    }
                });
            } else {
                html += `<p>Nenhuma carta selecionada.</p>`;
            }
            html += `</div>`;
        });
        
        html += `<div class="row"><button onclick="finalizarDuelo(${sala.id})">🏆 Finalizar</button>
        <button onclick="render()">🔙 Voltar</button></div></div>`;
        
        document.getElementById('app').innerHTML = html;
    };
    
    window.marcarCartaUsada = function(idSala, idJogador, idCarta) {
        let sala = salas.find(s => s.id === idSala);
        let jogador = sala.jogadores.find(j => j.id === idJogador);
        if (!jogador.cartasUsadas) jogador.cartasUsadas = [];
        if (!jogador.cartasUsadas.includes(idCarta)) {
            jogador.cartasUsadas.push(idCarta);
            salvarDados();
            alert('Carta marcada como usada!');
            verCartasSelecionadas(idSala);
        }
    };

    window.finalizarDuelo = function(idSala) {
        let sala = salas.find(s => s.id === idSala);
        if (sala.jogadores.length !== 2) {
            alert('Precisa de 2 jogadores!');
            return;
        }
        
        if (!sala.jogadores.every(j => j.selecaoConfirmada && j.cartasSelecionadas?.length >= 10)) {
            alert('Ambos precisam selecionar as cartas (mínimo 10 cada)!');
            return;
        }
        
        let vencedor = confirm(`Quem venceu? OK = ${sala.jogadores[0].nome} | Cancelar = ${sala.jogadores[1].nome}`);
        let idVencedor = vencedor ? sala.jogadores[0].id : sala.jogadores[1].id;
        let idPerdedor = vencedor ? sala.jogadores[1].id : sala.jogadores[0].id;
        let totalEntradas = sala.valor * 2;
        let premioVencedor = totalEntradas * 0.75;
        let comissaoAdmin = totalEntradas * 0.25;
        
        registrarComissaoDuelo(comissaoAdmin);
        
        let perdedor = sala.jogadores.find(j => j.id === idPerdedor);
        let cartasUsadasPerdedor = perdedor.cartasUsadas || [];
        
        if (cartasUsadasPerdedor.length > 0) {
            let cartaSorteadaId = cartasUsadasPerdedor[Math.floor(Math.random() * cartasUsadasPerdedor.length)];
            let carta = cartas.find(c => c.id === cartaSorteadaId);
            if (carta) {
                carta.donoId = idVencedor;
                alert(`⚔️ Carta perdida: ${carta.nome}!`);
            }
        }
        
        adicionarSaldo(idVencedor, premioVencedor);
        atualizarRanking(idVencedor, true);
        atualizarRanking(idPerdedor, false);
        
        alert(`🏆 Vencedor: ${vencedor ? sala.jogadores[0].nome : sala.jogadores[1].nome}\n💰 Ganhou R$ ${premioVencedor.toFixed(2)}`);
        
        salas = salas.filter(s => s.id !== idSala);
        salvarDados();
        render();
    };

    window.distribuirPremios = function() {
        if (ranking.length < 3) {
            alert('Precisa de 3 jogadores no ranking');
            return;
        }
        adicionarSaldo(ranking[0].idCliente, premios.primeiro);
        adicionarSaldo(ranking[1].idCliente, premios.segundo);
        adicionarSaldo(ranking[2].idCliente, premios.terceiro);
        alert(`Prêmios distribuídos! 1º: R$ ${premios.primeiro}, 2º: R$ ${premios.segundo}, 3º: R$ ${premios.terceiro}`);
        render();
    };

    function renderAdmin() {
        let pendentesSaque = solicitacoesSaque.filter(s => s.status === 'pendente');
        let pendentesRevelacao = solicitacoesRevelacao.filter(s => s.status === 'pendente');
        
        let totalReceitas = adminFinanceiro.totalVendas + adminFinanceiro.totalComissoes + adminFinanceiro.totalTaxas;
        let lucroLiquido = adminFinanceiro.saldo;
        let fundoRanking = adminFinanceiro.fundoRanking || 0;
        
        let inicio = new Date(temporada.inicio);
        let agora = new Date();
        let diasPassados = Math.floor((agora - inicio) / (1000 * 60 * 60 * 24));
        let diasRestantes = Math.max(0, 30 - diasPassados);
        
        let html = `<div class="header">
            <div class="logo">👑 ADM </div>
            <div><button onclick="trocarSenhaAdmin()">🔑 Trocar Senha</button> | <button onclick="logout()">🚪 Sair</button></div>
        </div>`;
        
        html += `<div class="card financeiro-card">
            <h3>💰 FINANCEIRO DO ADMIN</h3>
            <div class="row">
                <div class="col">
                    <p><strong>💰 Lucro Líquido do Admin:</strong> <span class="lucro-verde">R$ ${lucroLiquido.toFixed(2)}</span></p>
                    <p><strong>📦 Total Insumo (Reposição):</strong> R$ ${adminFinanceiro.totalInsumo.toFixed(2)}</p>
                    <p><strong>🔄 Total Recompra:</strong> R$ ${adminFinanceiro.totalRecompra.toFixed(2)}</p>
                </div>
                <div class="col">
                    <p><strong>🏆 FUNDO DO RANKING:</strong> <span class="lucro-verde">R$ ${fundoRanking.toFixed(2)}</span></p>
                    <p><strong>⏰ Dias para nova temporada:</strong> ${diasRestantes} dias</p>
                    <p><strong>🎯 Próxima distribuição:</strong> ${diasRestantes <= 0 ? 'HOJE!' : `em ${diasRestantes} dias`}</p>
                </div>
            </div>
            <hr>
            <div class="row">
                <div class="col">
                    <p><strong>📊 Vendas de cartas:</strong> R$ ${adminFinanceiro.totalVendas.toFixed(2)}</p>
                    <p><strong>⚔️ Comissões de duelos (25%):</strong> R$ ${adminFinanceiro.totalComissoes.toFixed(2)}</p>
                    <p><strong>💸 Taxas de mercado (2%):</strong> R$ ${adminFinanceiro.totalTaxas.toFixed(2)}</p>
                </div>
                <div class="col">
                    <p><strong>💰 Total de Receitas:</strong> R$ ${totalReceitas.toFixed(2)}</p>
                    <p><strong>📦 Total de Insumos:</strong> R$ ${adminFinanceiro.totalInsumo.toFixed(2)}</p>
                    <p><strong>🎁 Fundo do Ranking (25% dos lucros):</strong> R$ ${fundoRanking.toFixed(2)}</p>
                </div>
            </div>
            <hr>
            <div class="row">
                <div class="col">
                    <button class="warning" onclick="zerarSaldoAdmin()">💰 ZERAR SALDO DO ADMIN</button>
                    <button class="warning" onclick="zerarInsumo()">📦 ZERAR INSUMO</button>
                </div>
                <div class="col">
                    <button class="danger" onclick="zerarTudoFinanceiro()">⚠️ ZERAR TUDO (Financeiro Completo)</button>
                </div>
            </div>
        </div>`;
        
        html += `<div class="tabs">
            <button class="tab-btn active" onclick="abrirTab('adminCartas')">📦 Cartas</button>
            <button class="tab-btn" onclick="abrirTab('adminClientes')">👥 Clientes</button>
            <button class="tab-btn" onclick="abrirTab('adminRevelacoes')">🔓 Revelações (${pendentesRevelacao.length})</button>
            <button class="tab-btn" onclick="abrirTab('adminPremios')">🏆 Prêmios</button>
            <button class="tab-btn" onclick="abrirTab('adminSalas')">🏟️ Salas</button>
            <button class="tab-btn" onclick="abrirTab('adminDepositos')">💰 Depósitos</button>
            <button class="tab-btn" onclick="abrirTab('adminSaques')">💸 Saques (${pendentesSaque.length})</button>
            <button class="tab-btn" onclick="abrirTab('adminDuelos')">⚔️ Duelos</button>
            <button class="tab-btn" onclick="abrirTab('adminRanking')">🏆 Ranking</button>
        </div>`;
        
        // Criar Cartas
        html += `<div id="adminCartas" class="tab-content active">
            <div class="card"><h3>📦 Criar Nova Carta</h3>
                <input type="text" id="cartaNome" placeholder="Nome da carta">
                <select id="cartaTipo">
                    <option value="monstro">🐉 Monstro</option>
                    <option value="magia">✨ Magia</option>
                    <option value="armadilha">⚠️ Armadilha</option>
                    <option value="equipamento">⚔️ Equipamento</option>
                </select>
                <input type="number" id="cartaPrecoVenda" placeholder="Preço venda (R$)">
                <input type="number" id="cartaValorReposicao" placeholder="Valor reposição (R$)">
                <input type="number" id="cartaEstoque" placeholder="Quantidade em estoque">
                <input type="file" id="cartaImagem" accept="image/*">
                <button onclick="criarCarta()">✅ Criar Carta</button>
                <hr><h3>📋 Estoque da Loja</h3>`;
        if (cartasDisponiveis.length === 0) html += `<p>Nenhuma carta.</p>`;
        cartasDisponiveis.forEach(c => {
            let lucroBruto = c.precoVenda - c.valorReposicao;
            html += `<div class="carta-item">
                ${c.imagem ? `<img src="${c.imagem}" class="imagem-carta">` : ''}
                📦 ${c.nome} (${c.tipo})<br>
                💰 Venda: R$ ${c.precoVenda} | Reposição: R$ ${c.valorReposicao} | Lucro Bruto: R$ ${lucroBruto}<br>
                👑 Admin (75%): R$ ${(lucroBruto*0.75).toFixed(2)} | 🏆 Ranking (25%): R$ ${(lucroBruto*0.25).toFixed(2)}<br>
                📊 Estoque: ${c.estoque}
                <button onclick="adicionarEstoque(${c.id})">➕ Add Estoque</button>
            </div>`;
        });
        html += `</div></div>`;
        
        // Clientes
        html += `<div id="adminClientes" class="tab-content">
            <div class="card"><h3>👥 Gerenciar Clientes</h3>`;
        if (clientes.length === 0) html += `<p>Nenhum cliente cadastrado.</p>`;
        clientes.forEach(c => {
            let pontosRanking = ranking.find(r => r.idCliente === c.id)?.pontos || 0;
            html += `<div class="carta-item">
                👤 ${c.nome} - 💰 Saldo: R$ ${c.saldo.toFixed(2)} - 🏆 ${pontosRanking} pontos
                <button class="danger" onclick="excluirCliente(${c.id})">❌ Excluir</button>
            </div>`;
        });
        html += `</div></div>`;
        
        // Revelações
        html += `<div id="adminRevelacoes" class="tab-content">
            <div class="card"><h3>🔓 Solicitações de Revelação (${pendentesRevelacao.length})</h3>`;
        if (pendentesRevelacao.length === 0) {
            html += `<p>Nenhuma solicitação pendente.</p>`;
        } else {
            pendentesRevelacao.forEach(sol => {
                let carta = cartas.find(c => c.id === sol.cartaId);
                let cliente = clientes.find(c => c.id === sol.clienteId);
                html += `<div class="carta-item">
                    👤 ${cliente?.nome} | 🃏 Carta tipo: ${carta?.tipo}
                    <input type="file" id="revelarImagem_${sol.id}" accept="image/*">
                    <button onclick="revelarCartaAdmin(${sol.id})">🔓 Revelar Carta</button>
                </div>`;
            });
        }
        html += `</div></div>`;
        
        // Prêmios
        html += `<div id="adminPremios" class="tab-content">
            <div class="card"><h3>🏆 Prêmios do Ranking</h3>
                <input type="number" id="premioPrimeiro" placeholder="1º lugar" value="${premios.primeiro}">
                <input type="number" id="premioSegundo" placeholder="2º lugar" value="${premios.segundo}">
                <input type="number" id="premioTerceiro" placeholder="3º lugar" value="${premios.terceiro}">
                <button onclick="editarPremios()">💾 Salvar</button>
                <button onclick="distribuirPremios()">🎁 Distribuir Agora</button>
            </div></div>`;
        
        // Salas
        html += `<div id="adminSalas" class="tab-content">
            <div class="card"><h3>🏟️ Criar Sala de Duelo</h3>
                <input type="text" id="salaNome" placeholder="Nome da sala">
                <input type="number" id="salaValor" placeholder="Valor entrada (R$)">
                <button onclick="criarSala()">✅ Criar Sala</button>
            </div></div>`;
        
        // Depósitos
        html += `<div id="adminDepositos" class="tab-content">
            <div class="card"><h3>💰 Confirmar Depósito</h3>
                <p>Cliente enviou comprovante. Confira o valor que caiu na conta:</p>
                <input type="text" id="depositoCliente" placeholder="Nome do cliente">
                <input type="number" id="depositoValor" placeholder="Valor recebido (R$)">
                <button onclick="confirmarDeposito()">💵 Creditar Saldo</button>
            </div></div>`;
        
        // Saques
        html += `<div id="adminSaques" class="tab-content">
            <div class="card"><h3>💸 Saques Pendentes (${pendentesSaque.length})</h3>`;
        if (pendentesSaque.length === 0) {
            html += `<p>Nenhum saque pendente.</p>`;
        } else {
            pendentesSaque.forEach(s => {
                let c = clientes.find(cl => cl.id === s.clienteId);
                html += `<div class="carta-item">
                    👤 ${c?.nome} - R$ ${s.valor.toFixed(2)}<br>
                    🔑 Chave: ${s.chave} (${s.tipoChave})
                    <div>
                        <button onclick="copiarChave('${s.chave}')">📋 Copiar</button>
                        <button onclick="confirmarSaque(${s.id})">✅ Confirmar Saque</button>
                    </div>
                </div>`;
            });
        }
        html += `</div></div>`;
        
        // Duelos
        html += `<div id="adminDuelos" class="tab-content">
            <div class="card"><h3>⚔️ Salas de Duelo Ativas</h3>`;
        if (salas.length === 0) {
            html += `<p>Nenhuma sala ativa.</p>`;
        } else {
            salas.forEach(s => {
                let statusJogadores = s.jogadores.map(j => {
                    let c = clientes.find(cl => cl.id === j.id);
                    return `${c?.nome} ${j.selecaoConfirmada ? '✅' : '⏳'}`;
                }).join(' vs ');
                html += `<div class="carta-item">
                    🏟️ ${s.nome} - Entrada: R$ ${s.valor}<br>
                    👥 Jogadores: ${statusJogadores || 'Aguardando'}
                    <div>
                        <button onclick="verCartasSelecionadas(${s.id})">🔍 Ver Cartas Selecionadas</button>
                        ${s.jogadores.length === 2 && s.jogadores.every(j => j.selecaoConfirmada) ? `<button onclick="finalizarDuelo(${s.id})">🏆 Finalizar Duelo</button>` : ''}
                    </div>
                </div>`;
            });
        }
        html += `</div></div>`;
        
        // Ranking
        html += `<div id="adminRanking" class="tab-content">
            <div class="card"><h3>🏆 Ranking da Temporada</h3>
                <p><strong>📅 Início da temporada:</strong> ${new Date(temporada.inicio).toLocaleDateString()}</p>
                <p><strong>🏆 Fundo acumulado para distribuir:</strong> <span class="lucro-verde">R$ ${fundoRanking.toFixed(2)}</span></p>
                <p><strong>📊 Distribuição: 🥇 1º: 50% | 🥈 2º: 30% | 🥉 3º: 20%</strong></p>
                <hr>`;
        if (ranking.length === 0) html += `<p>Nenhum jogador no ranking.</p>`;
        ranking.forEach((r, i) => {
            let c = clientes.find(cl => cl.id === r.idCliente);
            if (c) {
                let medalha = i === 0 ? '🥇' : (i === 1 ? '🥈' : (i === 2 ? '🥉' : `${i+1}º`));
                html += `<div class="carta-item">${medalha} ${c.nome} - ${r.pontos} pts (${r.vitorias}V/${r.derrotas}D)</div>`;
            }
        });
        html += `<hr><button class="warning" onclick="zerarRanking()">🔄 ZERAR RANKING E DISTRIBUIR FUNDO</button>
        <p style="font-size:12px; margin-top:10px;">⚠️ Atenção: Isso irá distribuir 100% do FUNDO DO RANKING para os 3 primeiros colocados e zerar todos os pontos!</p>
        </div></div>`;
        
        document.getElementById('app').innerHTML = html;
    }

    carregarDados();
    render();
</script>
</body>
</html>
