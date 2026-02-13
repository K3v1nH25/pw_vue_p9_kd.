<template>
  <div class="container">
    <div class="formulario-auto">
      <form action="">
        <h2>Vehiculo</h2>
        <p type="Token"><input type="text" /></p>
        <p type="Marca"><input type="text" /></p>
        <p type="Modelo"><input type="text" /></p>
        <p type="Chasis"><input type="text" /></p>
        <p type="Fecha de Fabricacion"><input type="date" /></p>
        <p type="Fecha Matricula"><input type="date" /></p>

        <div class="btn-guardar">
          <button v-on:click="guardarVehiculo()">Guardar</button>
        </div>
      </form>
    </div>

    <div class="tabla-auto">
      <h2>Lista de Vehículos</h2>
      <table border="1">
        <thead>
          <tr>
            <th>Token</th>
            <th>Marca</th>
            <th>Modelo</th>
            <th>Chasis</th>
            <th>Fecha de Fabricación</th>
            <th>Fecha de Matrícula</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="vehiculo in vehiculos" :key="vehiculo.id">
            <td>{{ vehiculo.token }}</td>
            <td>{{ vehiculo.marca }}</td>
            <td>{{ vehiculo.modelo }}</td>
            <td>{{ vehiculo.chasis }}</td>
            <td>{{ vehiculo.fechaFabricacion }}</td>
            <td>{{ vehiculo.fechaMatricula }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      vehiculos: [
        {
          id: 1,
          token: "",
          marca: "",
          modelo: "",
          chasis: "",
          fechaFabricacion: "",
          fechaMatricula: ""
        }
      ]
    }
  },
  methods: {
    guardarVehiculo() {
      
    }
  }
}
</script>

<style scoped>
input:hover {
  background-color: #ffffff;
  color: #333;
  border: 2px solid #4CAF50;
  box-shadow: 0 0 8px rgba(76, 175, 80, 0.5);
}
.container {
  max-width: 1000px;
  margin: 0 auto;
  padding: 20px;
}

.formulario-auto {
  margin-bottom: 40px;
}

.formulario-auto form {
  background-color: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.formulario-auto h2 {
  color: #333;
  margin-bottom: 20px;
}

.formulario-auto p {
  margin-bottom: 15px;
}

.formulario-auto input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
  box-sizing: border-box;
}

.btn-guardar {
  margin-top: 20px;
  text-align: center;
}

.btn-guardar button {
  padding: 10px 30px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.btn-guardar button:hover {
  background-color: #45a049;
}

.tabla-auto {
  background-color: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.tabla-auto h2 {
  color: #333;
  margin-bottom: 20px;
}

.tabla-auto table {
  width: 100%;
  border-collapse: collapse;
  background-color: white;
}

.tabla-auto table thead {
  background-color: #4CAF50;
  color: white;
}

.tabla-auto table th,
.tabla-auto table td {
  padding: 12px;
  text-align: left;
  border: 1px solid #ddd;
}

.tabla-auto table tbody tr:nth-child(even) {
  background-color: #f5f5f5;
}

.tabla-auto table tbody tr:hover {
  background-color: #e8f5e9;
}
</style>