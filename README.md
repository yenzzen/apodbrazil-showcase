
# 🌌 ApodBrazil - Plataforma de Curadoria de Imagens Astronômicas

[![Next.js](https://img.shields.io/badge/Next.js-16.1.6-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.4-61DAFB?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase)](https://supabase.com/)
[![AWS S3](https://img.shields.io/badge/AWS-S3-FF9900?logo=amazon-aws)](https://aws.amazon.com/s3/)
[![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?logo=vercel)](https://vercel.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **🌐 Site ao vivo:** [www.apodbrazil.com](https://www.apodbrazil.com/)
>
> **📊 Status:** Em produção há mais de 1 ano | 500+ imagens publicadas
>
> **🏛️ Instituição:** UTFPR - Universidade Tecnológica Federal do Paraná

---

## 🔭 Visão Geral do Projeto

**ApodBrazil** é uma plataforma full-stack moderna desenvolvida para a curadoria colaborativa e divulgação de imagens astronômicas capturadas por astrônomos amadores e profissionais brasileiros.

Inspirado no conceito do *Astronomy Picture of the Day (APOD)* da NASA, o projeto adapta essa ideia para o contexto brasileiro, criando um espaço onde a comunidade pode submeter suas astrofotografias para avaliação por um corpo de jurados (referees). As melhores imagens são selecionadas e publicadas na galeria oficial, criando um acervo histórico da astrofotografia nacional.

### 💡 O Problema
Antes do ApodBrazil, a astrofotografia brasileira estava dispersa em redes sociais, sem um repositório centralizado que garantisse a qualidade técnica e preservasse os metadados astronômicos (equipamento, exposição, localização).

### 🚀 A Solução
Uma plataforma web robusta com:
1.  **Sistema de Submissão Estruturado:** Captura metadados técnicos precisos.
2.  **Arbitragem Distribuída:** Sistema de votação para jurados validarem a qualidade técnica e artística.
3.  **Galeria de Alta Performance:** Exibição otimizada de imagens em alta resolução.
4.  **Acervo Preservado:** Armazenamento seguro e organizado na nuvem.

## ✨ Features Principais

### 1. Sistema de Votação Distribuído
O coração da plataforma é o sistema de arbitragem. Jurados autenticados (Referees) acessam um painel exclusivo para votar ("Approve" ou "Reject") em imagens submetidas.

- **Fila Inteligente:** O sistema exibe apenas imagens que o jurado atual *ainda não votou*, otimizando o fluxo de trabalho.
- **Prevenção de Duplicidade:** Queries de banco de dados garantem que votos não sejam duplicados.
- **Estatísticas em Tempo Real:** Dashboard pessoal com métricas de aprovação/rejeição.

![Dashboard de votação](./assets/dashboard-votacao.png)

### 2. Galeria Pública Paginada
Exibição de mais de 500 imagens astronômicas de alta qualidade com performance otimizada.

- **Paginação Server-Side:** Utiliza `.range()` do Supabase para buscar apenas os registros necessários, garantindo carregamento rápido mesmo com milhares de imagens.
- **Metadados Completos:** Cada imagem exibe dados técnicos cruciais para a comunidade astronômica (Câmera, Telescópio, Filtros, Tempo de Exposição).

![Galeria](./assets/galeria.png)

### 3. Visualizador Interativo Avançado
Componente customizado para análise detalhada de imagens de alta resolução.

- **Zoom Profundo:** Capacidade de zoom de até 10x para inspeção de detalhes em nebulosas e galáxias.
- **Gestos Touch:** Suporte nativo a *pinch-to-zoom* e *drag* em dispositivos móveis.
- **Cálculo Matemático Preciso:** O zoom ocorre exatamente no ponto do cursor/toque, mantendo a referência visual.

![Zoom](./assets/zoom.png)

### 4. Sistema de Autenticação Multi-Camada
Implementação robusta de segurança utilizando Supabase Auth com Server-Side Rendering (SSR).

- **Role-Based Access Control (RBAC):** Distinção clara entre `Admin`, `Referee` e `User`.
- **Middleware de Proteção:** Rotas sensíveis (`/dashboard`, `/settings`) são protegidas no servidor antes mesmo da renderização.
- **Sessões Persistentes:** Cookies HTTP-only seguros para gerenciamento de sessão.

---

## 🏗️ Arquitetura Técnica

A arquitetura foi projetada para ser escalável, segura e de baixo custo, utilizando serviços serverless e edge computing.

```mermaid
graph TD
    subgraph "Frontend Layer (Vercel Edge)"
        Client[Client Browser]
        NextApp[Next.js 16 App Router]
        Middleware[Auth Middleware]
    end

    subgraph "Data & Auth Layer (Supabase)"
        Auth[Supabase Auth]
        DB[(PostgreSQL Database)]
        Realtime[Realtime Subscriptions]
    end

    subgraph "Storage Layer (AWS)"
        S3[AWS S3 Bucket sa-east-1]
    end

    Client -->|HTTPS| NextApp
    NextApp -->|SSR Requests| DB
    NextApp -->|Auth Check| Auth
    Middleware -->|Protect Routes| NextApp
    
    NextApp -->|Upload/Read| S3
    
    Client -->|Interactive Zoom| NextApp
```

### Decisões Técnicas Chave

1.  **Next.js 16 com Server Components:**
    - Escolhido para maximizar performance e SEO. Queries de banco de dados são executadas diretamente no servidor, reduzindo o bundle JavaScript enviado ao cliente e protegendo a lógica de negócios.

2.  **Supabase (BaaS):**
    - Substitui a necessidade de um backend tradicional. Oferece banco de dados PostgreSQL robusto, autenticação integrada e Row Level Security (RLS) para proteção de dados granular.

3.  **AWS S3 para Storage:**
    - Utilizado devido ao baixo custo e alta durabilidade para armazenar arquivos grandes (imagens astronômicas em alta resolução). A estrutura de pastas (`/YYYY/MM/DD/`) facilita a organização e backup.

4.  **Paginação Server-Side:**
    - Implementada via queries SQL otimizadas (`LIMIT/OFFSET`) em vez de filtragem no cliente, essencial para escalar para milhares de registros sem degradar a performance.

---

## 🛠️ Stack Tecnológica Completa

### Frontend Core
-   **Next.js 16.1.6:** Framework React moderno com App Router.
-   **React 19.2.4:** Biblioteca UI, utilizando as novas features de Actions e Server Components.
-   **TypeScript 5.9.3:** Tipagem estática rigorosa para garantir robustez e manutenibilidade.

### UI & UX
-   **Tailwind CSS 3.4:** Estilização utility-first rápida e responsiva.
-   **Radix UI:** Componentes primitivos acessíveis (Dialogs, Dropdowns, Toggles) sem estilo base, permitindo total customização.
-   **Lucide React:** Ícones SVG leves e consistentes.
-   **React Hook Form + Zod:** Gerenciamento de formulários complexos com validação de schema rigorosa (type-safe).

### Backend & Data
-   **Supabase:**
    -   **PostgreSQL:** Banco de dados relacional.
    -   **Auth:** Gerenciamento de usuários e sessões.
-   **SWR:** Hooks para data fetching com cache e revalidação automática.
-   **AWS SDK v3:** Cliente modular para comunicação com S3.

### Infraestrutura & Deploy
-   **Vercel:** Plataforma de hospedagem e CI/CD.
-   **AWS S3 (sa-east-1):** Armazenamento de objetos (imagens).
-   **Google Analytics:** Monitoramento de tráfego e métricas de usuário.

---

## 💻 Destaques de Implementação

### 1. Middleware de Autenticação e RBAC
Proteção de rotas no nível do servidor, verificando não apenas a sessão, mas também a `role` do usuário para áreas administrativas.

```typescript
// src/proxy.ts (Middleware simplificado)
export async function middleware(request: NextRequest) {
  const supabase = createServerClient(/* config */)
  const { data: { user } } = await supabase.auth.getUser()
  
  // 1. Redireciona se não autenticado
  if (!user) {
    return NextResponse.redirect(new URL('/auth/signin', request.url))
  }

  // 2. Verificação de Role para rota /settings (Admin Only)
  if (request.nextUrl.pathname.startsWith('/settings')) {
    const { data: roleData } = await supabase
      .from('roles')
      .select('role')
      .eq('email', user.email)
      .single()
      
    if (roleData?.role !== 'admin') {
      return NextResponse.redirect(new URL('/not-allowed', request.url))
    }
  }

  return NextResponse.next()
}
```

### 2. Query de Votação Otimizada
Para evitar que jurados vejam imagens que já votaram, utilizo uma estratégia de exclusão eficiente. Primeiro, busco os IDs votados, e então faço uma query excluindo esses IDs.

```typescript
// src/app/(private)/dashboard/images/page.tsx
async function getFilteredImages(userEmail: string, page: number) {
  // 1. Busca IDs das imagens JÁ votadas por este usuário
  const { data: votedVotes } = await supabase
    .from('votes')
    .select('image_id')
    .eq('email', userEmail)

  const votedIds = votedVotes?.map(v => v.image_id) || []

  // 2. Busca imagens que NÃO estão na lista de IDs votados
  let query = supabase
    .from('images')
    .select('*', { count: 'exact' }) // Traz contagem total para paginação
    .order('created_at', { ascending: false })
    .range(offset, offset + ITEMS_PER_PAGE - 1)

  if (votedIds.length > 0) {
    query = query.not('id', 'in', `(${votedIds.join(',')})`)
  }

  return await query
}
```

### 3. Upload Estruturado S3
Organização automática de arquivos baseada em data para evitar diretórios gigantescos e facilitar manutenção.

```typescript
// src/app/api/aws/s3/upload_file/route.ts
const now = new Date()
// Cria estrutura: images/2024/02/15/arquivo.jpg
const fileKey = `images/${now.getFullYear()}/${String(now.getMonth() + 1).padStart(2, '0')}/${String(now.getDate()).padStart(2, '0')}/${file.name}`

await client.send(new PutObjectCommand({
  Bucket: process.env.BUCKET_NAME,
  Key: fileKey,
  Body: buffer,
  ContentType: file.type,
}))
```

---

## 🔄 Fluxos do Sistema

### Fluxo de Arbitragem (Votação)
O processo que garante a qualidade das imagens publicadas.

```mermaid
sequenceDiagram
    participant J as Jurado (Referee)
    participant APP as Aplicação Web
    participant DB as Supabase DB
    
    J->>APP: Login (/auth/signin)
    APP->>DB: Valida Credenciais
    DB-->>APP: Sessão OK + Role 'referee'
    
    J->>APP: Acessa Dashboard (/dashboard/images)
    APP->>DB: Query: "Imagens que J ainda não votou"
    DB-->>APP: Lista de imagens pendentes
    
    J->>APP: Seleciona Imagem
    APP->>DB: Busca detalhes completos
    
    J->>APP: Vota "Aprovar" ou "Rejeitar"
    APP->>DB: INSERT into 'votes' (user_id, image_id, value)
    DB-->>APP: Confirmação
    
    APP->>J: Remove imagem da lista e mostra próxima
```

### Fluxo de Submissão Pública
Como os astrônomos enviam suas imagens para a plataforma.

1.  **Acesso:** Usuário anônimo acessa `/form`.
2.  **Preenchimento:** Dados pessoais, dados técnicos (equipamento, exposição) e upload da imagem.
3.  **Upload S3:** Imagem enviada diretamente para bucket AWS S3 via API Route segura.
4.  **Registro:** Metadados salvos na tabela `images` do Supabase com status "Pendente".
5.  **Fila:** Imagem entra automaticamente na fila de votação dos jurados.

---

## 📈 Métricas e Impacto

O projeto não é apenas um conceito, mas uma plataforma viva utilizada pela comunidade astronômica brasileira.

| Métrica | Valor |
| :--- | :--- |
| **Tempo em Produção** | 1+ Ano |
| **Imagens Publicadas** | 500+ |
| **Uptime (Vercel)** | 99.9% |
| **Performance (Lighthouse)** | 90+ |

---

## 👨‍💻 Habilidades Demonstradas

Este projeto serviu como um laboratório prático para consolidar conhecimentos em arquitetura de software e desenvolvimento full-stack.

-   **Full-Stack Real:** Desenvolvimento completo, desde a modelagem do banco de dados (SQL) até o componente de UI interativo (React), passando pela infraestrutura (AWS/Vercel).
-   **Performance First:** Foco obsessivo em performance, utilizando Server Components e paginação eficiente para lidar com grandes volumes de dados.
-   **Segurança Aplicada:** Implementação prática de autenticação, autorização (RBAC), proteção contra injeção de SQL e gerenciamento seguro de credenciais.
-   **Resolução de Problemas Complexos:** Criação do sistema de votação distribuído e do visualizador de imagens com matemática vetorial para zoom.

---

<div align="center">
  <p>Desenvolvido com 💙 e ☕ por <strong>João Marcos Jensen Francisco</strong></p>
  <p><em>Este documento faz parte de um portfolio técnico (Shadow Repo). O código fonte completo está em um repositório privado por razões de segurança e propriedade intelectual.</em></p>
</div>
