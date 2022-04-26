Welcome to the Dio-desafio-github1 wiki!
#include <stdio.h>

int main(void) {
  int brancos, nulos, validos, total_votos, percentual1, percentual2, percentual3;
  //printf Qual o percentual da quantidade de votos?;
  printf("Qual a quantidade de votos brancos ?");
  scanf("%d", &brancos);
  printf("Qual a quantidade de votos nulos ?");
  scanf("%d", &nulos);
  printf("Qual a quantidade de votos validos ?");
  scanf("%d", &validos);
  total_votos= brancos + nulos + validos;
  printf("total de votos = %.0d\n", total_votos);
  percentual1 = brancos * 100;
  brancos = percentual1 / total_votos;
  printf ("Brancos = %.0d\n", brancos);
  percentual2= nulos * 100;
  nulos = percentual2 / total_votos;
  printf ("Nulos = %.0d\n", nulos);
  percentual3 = validos * 100;
  validos = percentual3 / total_votos;
  printf("Validos = %.0d\n", validos);
}
