matriculas, nomes, notas1, notas2, notas3, medias, situacoes = [], [], [], [], [], [], []
MAX_ALUNOS, semestre_fechado = 30, False

usuario = input("Login (Digite seu usuário): ").strip()
print(f"Bem-vindo(a), {usuario}!\n")

menu_principal = """
=================================================
1 - Cadastrar alunos        5 - Buscar aluno
2 - Lançar/alterar notas    6 - Recuperação final
3 - Listar alunos           7 - Fechar semestre
4 - Submenu Relatórios      0 - Sair
================================================="""

while True:
    print(menu_principal)
    op = input("Opção: ").strip()
    
    if op == '0':
        if input("Sair do sistema? (S/N): ").upper() == 'S': break

    elif op == '1':
        if len(nomes) >= MAX_ALUNOS: print(f"Limite de {MAX_ALUNOS} atingido!"); continue
        nom = input("Nome: ").strip()
        mat = input("Matrícula (números): ").strip()
        if nom in nomes or mat in matriculas or not mat.isdigit():
            print("Erro: Nome/Matrícula inválido ou já cadastrado!"); continue
            
        nomes.append(nom); matriculas.append(mat)
        notas1.append(0.0); notas2.append(0.0); notas3.append(0.0)
        medias.append(0.0); situacoes.append("Sem Notas")
        print("Cadastrado com sucesso!")

    elif op == '2':
        if semestre_fechado or not nomes: print("Aviso: Semestre fechado ou sem alunos."); continue
        b = input("Matrícula do aluno: ").strip()
        idx = -1
        for i in range(len(matriculas)):
            if matriculas[i] == b: idx = i; break
            
        if idx != -1:
            n1, n2, n3 = -1, -1, -1
            while not (0 <= n1 <= 10): n1 = float(input("Nota 1 (0 a 10): "))
            while not (0 <= n2 <= 10): n2 = float(input("Nota 2 (0 a 10): "))
            while not (0 <= n3 <= 10): n3 = float(input("Nota 3 (0 a 10): "))
                
            notas1[idx], notas2[idx], notas3[idx] = n1, n2, n3
            medias[idx] = (n1 + n2 + n3) / 3
            
            if medias[idx] >= 7.0: situacoes[idx] = "Aprovado"
            elif medias[idx] >= 5.0: situacoes[idx] = "Recuperacao"
            else: situacoes[idx] = "Reprovado"
            print(f"Notas lançadas! Média: {medias[idx]:.1f} - {situacoes[idx]}")
        else: print("Aluno não encontrado.")

    elif op == '3':
        if not nomes: print("Sem alunos."); continue
        print(f"\n{'Matrícula':<12} {'Nome':<20} {'Média':<7} {'Situação'}\n" + "-"*55)
        for i in range(len(nomes)):
            print(f"{matriculas[i]:<12} {nomes[i]:<20} {medias[i]:<7.1f} {situacoes[i]}")

    elif op == '4':
        if not nomes: print("Sem dados."); continue
        while True:
            print("\n--- RELATÓRIOS --- \n1-Estatísticas | 2-Ranking Média | 3-Exportar TXT | 0-Voltar")
            sub = input("Escolha: ")
            if sub == '0': break
            
            elif sub == '1':
                s_med = ap = rec = rep = 0
                maior, menor = medias[0], medias[0]
                for i in range(len(medias)):
                    s_med += medias[i]
                    if medias[i] > maior: maior = medias[i]
                    if medias[i] < menor: menor = medias[i]
                    if situacoes[i] == "Aprovado": ap += 1
                    elif situacoes[i] == "Recuperacao": rec += 1
                    elif situacoes[i] == "Reprovado": rep += 1
                
                print(f"\nMédia Geral: {s_med/len(nomes):.1f} | Maior: {maior:.1f} | Menor: {menor:.1f}")
                print(f"Aprovados: {ap} | Rec: {rec} | Reprovados: {rep}")

            elif sub == '2':
                t = len(medias)
                for i in range(t - 1):
                    for j in range(t - i - 1):
                        if medias[j] < medias[j + 1]:
                            medias[j], medias[j+1] = medias[j+1], medias[j]
                            nomes[j], nomes[j+1] = nomes[j+1], nomes[j]
                            matriculas[j], matriculas[j+1] = matriculas[j+1], matriculas[j]
                            notas1[j], notas1[j+1] = notas1[j+1], notas1[j]
                            notas2[j], notas2[j+1] = notas2[j+1], notas2[j]
                            notas3[j], notas3[j+1] = notas3[j+1], notas3[j]
                            situacoes[j], situacoes[j+1] = situacoes[j+1], situacoes[j]
                print("\n--- RANKING DE ALUNOS ---")
                for i in range(t): print(f"{i+1}º - {nomes[i]} | Média: {medias[i]:.1f} | {situacoes[i]}")

            elif sub == '3':
                try:
                    with open("relatorio.txt", "w", encoding="utf-8") as f:
                        f.write(f"{'Matrícula':<12} {'Nome':<20} {'Média':<7} {'Situação'}\n" + "-"*55 + "\n")
                        for i in range(len(nomes)):
                            f.write(f"{matriculas[i]:<12} {nomes[i]:<20} {medias[i]:<7.1f} {situacoes[i]}\n")
                    print("Arquivo 'relatorio.txt' exportado com sucesso!")
                except Exception as e: print(f"Erro: {e}")

    elif op == '5':
        termo = input("Digite Nome ou Matrícula: ").strip().lower()
        achou = False
        for i in range(len(nomes)):
            if nomes[i].lower() == termo or matriculas[i] == termo:
                print(f"\nNome: {nomes[i]} | Mat: {matriculas[i]} | Notas: {notas1[i]}, {notas2[i]}, {notas3[i]}")
                print(f"Média: {medias[i]:.1f} | Situação: {situacoes[i]}")
                achou = True; break
        if not achou: print("Aluno não encontrado.")

    elif op == '6':
        if semestre_fechado: print("Semestre fechado."); continue
        busca = input("Matrícula: ").strip()
        idx = -1
        for i in range(len(matriculas)):
            if matriculas[i] == busca: idx = i; break
            
        if idx != -1 and situacoes[idx] == "Recuperacao":
            n_rec = -1
            while not (0 <= n_rec <= 10): n_rec = float(input("Nota da Recuperação: "))
            
            menor = notas1[idx]
            if notas2[idx] < menor: menor = notas2[idx]
            if notas3[idx] < menor: menor = notas3[idx]
            
            if menor == notas1[idx]: notas1[idx] = n_rec
            elif menor == notas2[idx]: notas2[idx] = n_rec
            else: notas3[idx] = n_rec
            
            medias[idx] = (notas1[idx] + notas2[idx] + notas3[idx]) / 3
            situacoes[idx] = "Aprovado" if medias[idx] >= 7.0 else "Reprovado"
            print(f"Nova Média: {medias[idx]:.1f} - {situacoes[idx]}")
        else: print("Aluno não encontrado ou não está em recuperação.")

    elif op == '7':
        if not semestre_fechado and input("Fechar semestre permanentemente? (S/N): ").upper() == 'S':
            semestre_fechado = True
            print("Semestre fechado com sucesso.")
            
    else: print("Opção inválida!")
