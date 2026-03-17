# bacbo_bot.py
bacbo_bot.py
historico = []

def analisar():
    if len(historico) < 3:
        return "Aguardando mais resultados..."

    ultimos = historico[-3:]

    if ultimos.count("P") > ultimos.count("B"):
        return "SINAL: Apostar PLAYER"
    elif ultimos.count("B") > ultimos.count("P"):
        return "SINAL: Apostar BANKER"
    else:
        return "SINAL: Sem entrada"

while True:
    resultado = input("Digite resultado (P=Player, B=Banker, T=Tie): ")

    historico.append(resultado.upper())

    print("Histórico:", historico)
    print(analisar())
