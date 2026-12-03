# Concessionária (Kotlin)
> 📘 Repositório de estudo · curso Alura: Kotlin: desenvolva com coleções, arrays e listas · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Projeto desenvolvido com base num curso da instituição Alura
            Curso Citado:
           *Kotlin: desenvolva com coleções, arrays e listas
           
Objetivo do Projeto: 
    Desenvolver um projeto que represente uma concessionária e seus clientes 

## O que pratiquei aqui
- Domínio de concessionária: `Car`, `Suv`, `Client`, `People`, `Address`, `AddressHome` e `AddressCommercial`
- Funções de coleção sobre listas de clientes e SUVs (`funcoesList.kt`, `listCarsSuv.kt`, `listClients.kt`)
- Instâncias de exemplo em `test/`

## Stack
- Kotlin · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: abra a pasta no IntelliJ e rode `test/instanceConcessionaire.kt`.

## Por onde começar a ler
- [`src/main/kotlin/br/com/estudos/concessionaire/template/Concessionaire.kt`](src/main/kotlin/br/com/estudos/concessionaire/template/Concessionaire.kt) — classe principal
- [`src/main/kotlin/br/com/estudos/concessionaire/template/funcoesList.kt`](src/main/kotlin/br/com/estudos/concessionaire/template/funcoesList.kt) — funções sobre listas
- [`src/main/kotlin/br/com/estudos/concessionaire/test/instanceConcessionaire.kt`](src/main/kotlin/br/com/estudos/concessionaire/test/instanceConcessionaire.kt) — exemplo executável

## O que eu faria diferente hoje
- Usar `data class` e testes JUnit 5 nas regras de busca.
- Passar a usar Gradle e a organizar por pacote de domínio.
