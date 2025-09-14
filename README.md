<h1 align="center">Clean Code 🪐</h1>

<p align="center">
  <img width="1280" height="641" alt="image" src="https://github.com/user-attachments/assets/6cdbc968-b2c9-46e6-ae71-458c4afbfa3f" />
</p>

---

## 📖 Conceitos Fundamentais
<p align="center">
  <img width="686" height="386" alt="image" src="https://github.com/user-attachments/assets/126bcae7-9905-4bc6-a55d-8fe9d4a4569b" />
</p>

> 💡 **"Tudo é basicamente sobre SRP, os demais princípios são usados muitas vezes para que o SRP seja possível."**

📍 Significa que o **SRP (Princípio da Responsabilidade Única)** é a base de todo o código limpo e, para que isso seja possível, utilizamos muitas vezes o conjunto de princípios conhecidos como **SOLID**:

- **S:** Princípio da responsabilidade única.  
- **O:** Princípio do aberto e fechado.  
- **L:** Princípio da substituição de Liskov.  
- **I:** Princípio da segregação de interface.  
- **D:** Princípio da inversão de dependência.  

---

## ✍️ Boas práticas de declarações (métodos, classes, variáveis)

✅ Nomeações devem simbolizar a sua real intenção.  

❌ Evite <a href="https://pt.wikipedia.org/wiki/Nota%C3%A7%C3%A3o_h%C3%BAngara">notações húngaras</a>, pois podem tornar o código mais difícil de ler e entender.  

>  **"Qualquer tolo pode escrever um código que um computador entenda. Bons programadores escrevem códigos que os humanos possam entender."**

#### ⚠️ Dica importante: 
Use apenas **uma palavra por conceito**.

**Exemplo:**
```csharp
public class ExemploPalavraPorConceito
{
    // ❌ Ruim: inconsistência no nome
    public void ObterCliente() { }
    public void BuscarUsuario() { }
    public void GetByAno() { }

    // ✅ Bom: consistência no nome
    public void ObterPedido() { }
    public void ObterUsuario() { }
    public void ObterTransacao() { }
}
```
📌 Variáveis:

- Revelem intenções, sejam autoexplicativas.

📌 Métodos:

- Devem ser curtos e focados em uma única tarefa.
- Muitos argumentos podem indicar responsabilidade excessiva.

❓ Será que quando não passa de 40 linhas já não é um code smell?
❓ Você não poderia abstrair responsabilidades que não deveriam estar aqui?

📌 Classes:

- Devem ter nomes substantivos que descrevem claramente sua responsabilidade.
- Adicione contextos significativos.
- Devem ser pequenas, coesas e respeitar o SRP.

## 💬 A importância dos comentários

⚠️ Comentários não compensam um código ruim.
O código deve ser autoexplicativo.

✅ Bons comentários:

1. Direitos autorais e licenças.
2. Informações adicionais não explícitas no código.
3. Intenções por trás de um trecho.
4. Regras de negócio (cards, histórias de usuário).
5. Avisos de consequências.
6. To do: tarefas futuras.
7. Amplificações do que o código entrega.

❌ Comentários ruins:

1. Murmúrios vagos e sem valor.
2. "Diário de bordo" (longos demais).
3. Substituíveis por funções ou variáveis.
4. Comentários de fechamento de chave.
5. Em códigos que deveriam ser removidos.
6. Informações redundantes.
7. Descrever o óbvio em vez de melhorar o código.

> 📝 "Comentário, se existe, é porque precisa ser lido."

## 👃🏻 Sinais de Code Smell

📍 São sinais ou características que indicam possíveis problemas no código.

Exemplos:

1. Duplicação de código.
2. Métodos longos.
3. Classes grandes.
4. Comentários em excesso.
5. Variáveis globais.

> 📜 "Um código limpo é aquele que se lê como uma boa história bem escrita." — Handbook
> 💡 No desenvolvimento de software, o simples se torna o sofisticado.

Boas práticas:

1. Use nomes descritivos.
2. Funções que façam apenas uma única tarefa.
3. Elimine comentários desnecessários.
4. Use abstrações e simplificações.
5. Evite esconder erros ou tratar exceções de forma genérica.

## 🫂 Como promover o Clean Code em equipes?

Talvez esse seja o ponto mais importante. Uma dica honesta e essencial:

✅ Lidere pelo exemplo!
Não cobre código limpo se você mesmo não aplica na prática.

Incentive boas práticas, como:

**The Boy Scout Rule (A regra do bom escoteiro):**

1. Refatore.
2. Teste.
3. Renomeie.
4. Documente.
5. Organize.
6. Otimize.

> 🌲 "Sempre deixe o acampamento mais limpo do que você encontrou."

📌 Outras boas práticas:

- Dê feedbacks contínuos.
- Estabeleça padrões comuns.
- Refatore de forma gradual e incremental.
- Aplique a regra de Pareto (80/20):
- Concentre-se nos 20% críticos da aplicação que impactam os outros 80%.
