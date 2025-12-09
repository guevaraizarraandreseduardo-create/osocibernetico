<?php
// Programa en PHP para separar números pares e impares

// Pedimos al usuario cuántos números quiere ingresar
echo "¿Cuántos números desea ingresar?: ";
$cantidad = intval(trim(fgets(STDIN)));

$pares = [];
$impares = [];

// Bucle para recibir los números
for ($i = 1; $i <= $cantidad; $i++) {
    echo "Ingrese el número $i: ";
    $numero = intval(trim(fgets(STDIN)));

    if ($numero % 2 == 0) {
        $pares[] = $numero;
    } else {
        $impares[] = $numero;
    }
}

// Mostramos resultados
echo "\n--- Resultados ---\n";
echo "Números pares: " . implode(", ", $pares) . "\n";
echo "Números impares: " . implode(", ", $impares) . "\n";
?>
