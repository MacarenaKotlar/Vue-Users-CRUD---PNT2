<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios';

const users = ref([])

const form = ref({
  name: '',
  email: '',
  companyName: ''
})

const isEdit = ref(false)
const currentId = ref(null)
const url = 'https://jsonplaceholder.typicode.com/users';


const fetchUsers = async () => {
  try {
    const response = await axios.get(url);
    users.value = response.data;
  } catch (error) {
    console.error('Error fetching users:', error);
  }
}


// crear la funcion para crear un usuario o editarlo
const saveUser = async () => {
  try {
    if (isEdit.value){
      //actualizar el usuario
      await axios.put(`${url}/${currentId.value}`, form.value);
    alert('Usuario actualizado con éxito');

    }else{
      //crear la publi
      await axios.post(url, form.value);
      alert('Usuario creado con éxito');
    }

    //limpiar el formulario
    form.value = {
      name: '',
      email: '',
      companyName: ''
    }
    isEdit.value = false;
    currentId.value = null;
  } catch (error) {
    console.error('Error saving user:', error);
  }
}


const deleteUser = async (id) => {
  try {
    await axios.delete(`${url}/${id}`);
    users.value = users.value.filter(u => u.id !== id);
    alert('Usuario eliminado con éxito');
  } catch (error) {
    console.error('Error deleting user:', error);
  }
}

const editarUser = (user) => {
  isEdit.value = true;
  form.value = {
    name: user.name,
    email: user.email,
    companyName: user.company.name
  }
  currentId.value = user.id;
}

onMounted(() => {
  fetchUsers();
})
</script>

<template>
  <form class="mb-3" @submit.prevent="saveUser">
    <div class="mb-3">
      <label for="name" class="form-label">Nombre</label>
      <input v-model="form.name" type="text" class="form-control" id="name" placeholder="Nombre del usuario" required />
    </div>
    <div class="mb-3">
      <label for="email" class="form-label">Email</label>
      <input v-model="form.email" type="text" class="form-control" id="email" placeholder="Email del usuario" required />
    </div>
    <div class="mb-3">
      <label for="companyName" class="form-label">Nombre de la compañía</label>
      <input v-model="form.companyName" type="text" class="form-control" id="companyName" placeholder="Compañía del usuario" required />
    </div>
    <button type="submit"  class="btn" :class="isEdit ? 'btn-warning' : 'btn-success'">{{isEdit ? 'Actualizar' : 'Crear'}}</button>

  </form>



  <table class="table">
    <thead>
      <tr>
        <th scope="col">#ID</th>
        <th scope="col">Nombre</th>
        <th scope="col">Email</th>
        <th scope="col">Empresa</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="user in users" :key="user.id">
        <td>{{ user.id }}</td>
        <td>{{ user.name }}</td>
        <td>{{ user.email }}</td>
        <td>{{ user.company.name }}</td>
       
        <td>
          <button class="btn btn-warning" @click="editarUser(user)" >Editar</button>
          <button class="btn btn-danger" @click="deleteUser(user.id)" >Eliminar</button>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped></style>
