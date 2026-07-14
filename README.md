<div align="center">
  <img src="https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge" alt="Status Concluído">
  <img src="https://img.shields.io/badge/Role-Exploratory%20Data%20Analyst-blueviolet?style=for-the-badge" alt="Role">
  
  <br><br>
  
  <h1>📉 Case Study: Análise Exploratória de Dados (EDA) para Retenção de Clientes</h1>
  <p><i>Diagnóstico estratégico e plano de ação estruturado a partir da análise de uma base histórica com 250.000 clientes.</i></p>
</div>

<hr>

<h2>🎯 1. O Desafio de Negócio</h2>
<p>
  A empresa enfrenta um cenário crítico de perda de clientes, com uma taxa de cancelamento (Churn) aproximada de <strong>50%</strong>. 
  O objetivo deste estudo é analisar os dados de <strong>250 mil clientes</strong> para identificar os padrões de comportamento que diferenciam os clientes ativos daqueles que cancelaram o serviço, transformando dados brutos em inteligência competitiva e estratégias de retenção.
</p>

<div align="center">
  <table style="border: none; border-collapse: collapse; width: 100%; text-align: center;">
    <tr>
      <td style="width: 50%; padding: 15px; border: 1px solid #e2e8f0; border-radius: 8px; background-color: #f8fafc;">
        <span style="font-size: 24px; font-weight: bold; color: #2c3e50;">250.000</span><br>
        <span style="font-size: 11px; text-transform: uppercase; color: #7f8c8d; font-weight: bold;">Clientes Analisados</span>
      </td>
      <td style="width: 50%; padding: 15px; border: 1px solid #e2e8f0; border-radius: 8px; background-color: #fdf2f2; border-top: 3px solid #e74c3c;">
        <span style="font-size: 24px; font-weight: bold; color: #e74c3c;">~50%</span><br>
        <span style="font-size: 11px; text-transform: uppercase; color: #7f8c8d; font-weight: bold;">Taxa de Churn Atual</span>
      </td>
    </tr>
  </table>
</div>

<br>

<h2>🛠️ 2. Stack Tecnológica</h2>
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-3776AB?style=flat-square&logo=python&logoColor=white" alt="Seaborn">
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white" alt="Google Colab">
</p>

<hr>

<h2>📊 3. Principais Descobertas (Insights de Negócio)</h2>

<table>
  <thead>
    <tr style="background-color: #f1f5f9;">
      <th align="left" style="width: 30%;">Gargalo Identificado</th>
      <th align="left">Diagnóstico por Análise Exploratória (EDA)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Tipo de Contrato</strong></td>
      <td>Clientes no plano <strong>Mensal (Month-to-Month)</strong> concentram a quase totalidade dos cancelamentos. Os planos de adesão de <strong>1 ou 2 anos</strong> apresentam retenção fantástica, quase imunes ao churn.</td>
    </tr>
    <tr>
      <td><strong>Suporte Técnico</strong></td>
      <td>Forte correlação linear (<strong>0.59</strong>) com o cancelamento. Clientes ativos abrem entre 1 e 3 chamados. <strong>A partir do 4º acionamento ao suporte, a probabilidade de cancelamento dispara de forma drástica</strong>.</td>
    </tr>
    <tr>
      <td><strong>Inelasticidade de Preço</strong></td>
      <td>A distribuição das cobranças mensais (<code>monthly_charges</code>) é estatisticamente idêntica para ativos e cancelados (mediana em <strong>$70.00</strong>). O preço final não é o motivador do churn, apontando falhas em atendimento e experiência do cliente.</td>
    </tr>
    <tr>
      <td><strong>Tempo de Casa (Tenure)</strong></td>
      <td>O risco de cancelamento é inversamente proporcional ao tempo de casa. Os primeiros 90 dias de contrato representam a maior janela de vulnerabilidade.</td>
    </tr>
  </tbody>
</table>

<div style="background-color: #ebf5fb; border-left: 4px solid #2980b9; padding: 15px; margin: 15px 0; border-radius: 4px;">
  <p style="margin: 0; color: #2471a3; font-weight: bold;">
    💡 Insight Estratégico: O terceiro chamado de suporte é a última oportunidade de retenção ativa antes do cliente atingir o limite de tolerância (4º chamado).
  </p>
</div>

<hr>

<h2>🚀 4. Plano de Ação Recomendado</h2>

<ol>
  <li>
    <strong>Campanha de Migração Contratual</strong>
    <p>Criar incentivos comerciais e ofertas exclusivas para migrar clientes ativos de planos mensais instáveis para contratos anuais ou bianuais, aumentando diretamente o LTV (Lifetime Value).</p>
  </li>
  <li>
    <strong>Gatilho de Atendimento Preventivo (Sucesso do Cliente)</strong>
    <p>Implementar automação onde clientes que atingem o <strong>3º chamado de suporte</strong> são redirecionados para uma célula exclusiva e ágil de CS (Customer Success) para resolução prioritária do caso.</p>
  </li>
  <li>
    <strong>Estreitamento de Onboarding (90 dias)</strong>
    <p>Criar uma régua de contato intensiva e acompanhamento para novos clientes nos primeiros 3 meses de uso, reduzindo o churn precoce.</p>
  </li>
</ol>

<hr>

<h2>📂 5. Estrutura do Repositório</h2>
<ul>
  <li><code>Analise_Exploratoria_Churn.ipynb</code>: Notebook contendo o pipeline de análise exploratória, higienização dos dados e geração de gráficos estatísticos.</li>
</ul>

<hr>

<div align="center">
  <p>Desenvolvido por <strong>Letícia Mirela dos Santos Moreira</strong></p>
  <p><i>Exploratory Data Analyst | Portfólio de Projetos</i></p>
  
  <a href="https://github.com/seu-usuario-aqui">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</div>
