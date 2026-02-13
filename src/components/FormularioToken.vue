<template>
  <div class="container">
    <div class="fomrulario-token">
        <form action="">
            <h3>Token</h3>
            <p type="Usuario"><input type="text"></p>
            <p type="Password"><input type="password"></p>
            <p type="Rol"><input type="text"></p>
            <p type="Token"><input type="text"></p>

            <div class="btn-generar">
                <button v-on:click="GenerarToken()">Generar</button>
            </div>
        </form>

    </div>
  </div>
</template>

<script>
export default {

}
</script>

<style scoped>
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100px;
    background: (135deg, #667eea 0%, #764ba2 100%);
    padding: 20px;
}

.fomrulario-token {
    background: white;
    padding: 40px;
    border-radius: 10px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
    width: 100%;
    max-width: 400px;
}

form {
    display: flex;
    flex-direction: column;
}

form h3 {
    text-align: center;
    margin: 0 0 30px 0;
    color: #333;
    font-size: 28px;
    font-weight: 600;
}

form p {
    margin: 0 0 20px 0;
    display: flex;
    flex-direction: column;
}

form p::before {
    content: attr(type);
    margin-bottom: 8px;
    color: #555;
    font-weight: 500;
    font-size: 14px;
}

form input {
    padding: 12px 15px;
    border: 2px solid #e0e0e0;
    border-radius: 5px;
    font-size: 14px;
    transition: all 0.3s ease;
    font-family: inherit;
}

form input:focus {
    outline: none;
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
    background-color: #f8f9ff;
}

form input::placeholder {
    color: #bbb;
}

.btn-generar {
    margin-top: 10px;
}

.btn-generar button {
    width: 100%;
    padding: 12px 20px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border: none;
    border-radius: 5px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.btn-generar button:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
}

.btn-generar button:active {
    transform: translateY(0);
    box-shadow: 0 5px 10px rgba(102, 126, 234, 0.2);
}

@media (max-width: 600px) {
    .fomrulario-token {
        padding: 30px 20px;
    }

    form h3 {
        font-size: 24px;
    }
}

</style>

