<template>
    <heaader class="header">
        <div class="header-content">
            <h1>{{ title }}</h1>
            <p class="subtitle">Sistem Informasi Akademik</p>
        </div>
    </heaader>
</template>

<script>
export default {
    name: 'HeaderBar',
    props: {
        title: {
            type: String,
            required: true
        }
    }
}
</script>

<style scoped>
.header {
    background: linear-gradient(135deg, #0056b3, #0088ff);
    color: rgb(29, 59, 192);
    padding: 20px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    margin-bottom: 30px;
    border-radius: 0 0 15px 15px;
}

.header-content {
    max-width: 1200px;
    margin: 0 auto;
    text-align: center;
}

.subtitle {
    font-size: 0.9rem;
    opacity: 0.9;
    margin-top: 5px
}
</style>