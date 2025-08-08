<template>
    <div>
        <h1>Painel Adm!</h1>
        
        <table class="table">
            <thead>
                <tr>
                    <th>Nome</th>
                    <th>Email</th>
                    <th>Cargo</th>
                    <th>Ações</th>
                </tr> 
            </thead>
            <tbody>
                <tr v-for="user in users" :key="user.id">
                    <td>{{user.name}} </td>
                    <td>{{user.email}} </td>
                    <td>{{ processRole(user.role) }} </td>
                    <router-link :to="{name: 'UserEdit', params:{id: user.id}}"><button class="button is-success">Editar</button> 
                    <th><button class="button is-danger" @click="showModalUser(user.id)">Deletar</button></th>
            </tbody>
        </table> 
        <header>

        <div :class="{modal: true, 'is-active': showModal}">
            <div class="modal-background"></div>
            <div class="model-content"></div>

            <div class="card"></div>
            <div class="card-header"></div>
                <p class="card-header-title">
                Você quer realmente deletar este usuário?
                </p>
                </header>
                <div class="card-content">
                    <div class= "content">
                        <p>Bla bla bls</p>
                    </div>
                    <footer class="card-footer">
                        <a href="#" class="card-footer-item" @click="hideModal()">Cancelar</a>
                        <a href="#" class="card-footer-item" @click="deleteUser()">Sim, quero deletar!</a>
                    </footer>

                <button class="modal-close is-large" aria-label="close" @click="hideModal()"></button>           

</template>

<script>
import axios from 'axios'
export default {
    created(){


        var req = {
            headers: {
                authorization: "Bearer " + localStorage.getItem('token')
            }
        }

        axios.get("http://localhost:8080/user",req).then(res => {
            console.log(res);
        }).catch(err => {
            console.log(err);
        })
        console.log("OLÀ!") 
    },
    data()
    {
        return {
            users: [],
            showModal: true,
            deleteUserId: -1
        }
    },
    methods: {
        hideModal(){
            this.showModal = false;
        },
        showModalUser(id){
            this.deleteUserId = id;
            this.showModal = true;
        },
        deleteUser(){

            var req = {
                headers: {
                    authorization: "Bearer" + localStorage.getItem('token')
                }
            }

            axios.delete("http://localhost:8080/user/" + this.deleteUserId,req).then(res => {
                console.log(res);
                this.showModal = false;
                this.users = this.users.filters(u => u.id != this.deleteUserId);
            }).catch(err => {
                console.log(err);
                this.showModal = false;
            });
        }
    },
    filters: {
        processRole: function(value){
            if(value == 0){
                return "Usuário comun!";
            }else if(value == 1){
                return "Admin"
            }
        }
    }
}
</script>

<style scoped>

</style>