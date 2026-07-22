<div align="center">
	<h1>SINDy From Scratch
		<h4>Implementação do zero do algoritmo SINDy para descoberta de equações governantes.</h4>
</div>

---

Este repositório contém os estudos e o código-fonte desenvolvidos para compreensão matemática e a implementação do algoritmo **SINDy** (*Sparse Identification of Nonlinear Dynamics*) a partir do zero usando **Python**, aplicado inicialmente ao modelo de um Oscilador Harmônico Simples.

## Tecnologias a serem Instaladas

Para rodar o projeto e os notebooks localmente, você precisará ter o Python instalado na sua máquina junto com as bibliotecas do ecossistema científico:

- [Python 3.x](https://www.python.org/downloads/)
- [Jupyter Notebook](https://jupyter.org/install)

Bibliotecas Python necessárias:
```bash
pip install numpy matplotlib scipy
```

## Como Rodar o Projeto

Este projeto foi construído no formato de Notebooks Interativos para facilitar a visualização dos gráficos e o entendimento passo a passo da matemática envolvida.

1. Abra o terminal e navegue até a pasta raiz deste repositório.
2. Execute o comando para abrir o Jupyter:

   ```bash
   jupyter notebook
   ```

3. No navegador, abra o arquivo `sindy_implementation.ipynb`.
4. Você pode executar as células sequencialmente (`Shift + Enter`) para simular os dados, ver os gráficos sendo gerados e acompanhar a regressão esparsa descobrindo as equações automaticamente.

## Estrutura do Repositório

- **sindy_implementation.ipynb**: Notebook principal contendo todo o pipeline do algoritmo SINDy (geração de dados, construção da biblioteca de funções e regressão via STLSQ).
- **README.md**: Documentação do projeto.

## Author ✨

<table>
	<tr>
		<td align="center">
			<a href="https://github.com/Gabriel-Ciriaco">
				<img src="https://avatars.githubusercontent.com/u/66225865" width="100px;" alt=""/>
				<br>
				<sub>
					<b>Gabriel C. de Carvalho</b>
				</sub>
		</td>
	</tr>
</table>

## Contribuição

Se você quiser contribuir para este projeto, sinta-se à vontade para fazer um fork, enviar um pull request com suas melhorias ou abrir uma *issue*, caso tenha alguma dúvida ou sugestão!

## Licença

Este projeto está licenciado sob a Licença MIT - sinta-se à vontade para utilizá-lo para seus próprios estudos.
