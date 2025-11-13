# Gerador-de-Senhas-Aleatorias
Programa que gera uma senha aleatória.
import random
import string

def gerar_senha(tamanho):
    # Conjunto de caracteres: letras, números e símbolos
    caracteres = string.ascii_letters + string.digits + string.punctuation
    
    # Gera a senha aleatória
    senha = ''.join(random.choice(caracteres) for _ in range(tamanho))
    return senha

# Programa principal
if __name__ == "__main__":
    try:
        tamanho = int(input("Informe o tamanho da senha desejada: "))
        
        if tamanho <= 0:
            print("❌ O tamanho da senha deve ser maior que zero.")
        else:
            senha = gerar_senha(tamanho)
            print(f"\n🔑 Senha gerada: {senha}")
    except ValueError:
        print("⚠️ Por favor, digite um número inteiro válido.")
