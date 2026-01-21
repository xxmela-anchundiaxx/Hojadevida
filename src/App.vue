<template>
  <div class="app-container">
    <div class="cv">
      <!-- HEADER -->
      <header class="header">
        <div class="photo">
          <img :src="datosPersonales.foto" :alt="`Foto de ${datosPersonales.nombre}`" />
        </div>
        <div class="info">
          <h1>{{ datosPersonales.nombre }}</h1>
          <p>{{ datosPersonales.titulo }}</p>
        </div>
      </header>

      <!-- SIDEBAR -->
      <aside class="sidebar">
        <section>
          <h3>Perfil Profesional</h3>
          <p>{{ perfilProfesional }}</p>
        </section>

        <section>
          <h3>Datos Personales</h3>
          <ul>
            <li><strong>Cédula:</strong> {{ datosPersonales.cedula }}</li>
            <li><strong>Nacionalidad:</strong> {{ datosPersonales.nacionalidad }}</li>
            <li><strong>Fecha de nacimiento:</strong> {{ datosPersonales.fechaNacimiento }}</li>
            <li><strong>Lugar de nacimiento:</strong> {{ datosPersonales.lugarNacimiento }}</li>
            <li><strong>Dirección:</strong> {{ datosPersonales.direccion }}</li>
            <li><strong>Estado civil:</strong> {{ datosPersonales.estadoCivil }}</li>
          </ul>
        </section>

        <section>
          <h3>Habilidades</h3>
          <ul>
            <li v-for="habilidad in habilidades" :key="habilidad">{{ habilidad }}</li>
          </ul>
        </section>

        <section>
          <h3>Idiomas</h3>
          <ul>
            <li v-for="idioma in idiomas" :key="idioma">{{ idioma }}</li>
          </ul>
        </section>

        <section>
          <h3>Contacto</h3>
          <ul>
            <li>Email: {{ contacto.email }}</li>
            <li>Teléfono: {{ contacto.telefono }}</li>
            <li>{{ contacto.ubicacion }}</li>
          </ul>
        </section>
      </aside>

      <!-- CONTENT -->
      <main class="content">
        <!-- BOTONES -->
        <section class="acciones">
          <button @click="verTitulo">📄 Ver Título</button>
          <button @click="imprimirCV">🖨️ Imprimir CV</button>
        </section>

        <section>
          <h3>Objetivo Profesional</h3>
          <p>{{ objetivoProfesional }}</p>
        </section>

        <section>
          <h3>Formación Académica</h3>
          <div v-for="formacion in formacionAcademica" :key="formacion.titulo">
            <p>
              <strong>{{ formacion.titulo }}</strong
              ><br />
              {{ formacion.institucion }}
            </p>
            <br v-if="formacion !== formacionAcademica[formacionAcademica.length - 1]" />
          </div>
        </section>

        <section>
          <h3>Experiencia</h3>
          <div v-for="exp in experiencia" :key="exp.puesto">
            <p>
              <strong>{{ exp.puesto }}</strong
              ><br />
              {{ exp.descripcion }}
            </p>
          </div>
        </section>

        <section>
          <h3>Proyectos Académicos</h3>
          <ul>
            <li v-for="proyecto in proyectosAcademicos" :key="proyecto">{{ proyecto }}</li>
          </ul>
        </section>

        <section>
          <h3>Habilidades Técnicas</h3>
          <ul>
            <li v-for="habilidad in habilidadesTecnicas" :key="habilidad">{{ habilidad }}</li>
          </ul>
        </section>

        <section>
          <h3>Conocimientos Técnicos</h3>
          <ul>
            <li v-for="conocimiento in conocimientosTecnicos" :key="conocimiento">
              {{ conocimiento }}
            </li>
          </ul>
        </section>

        <section>
          <h3>Cursos y Certificaciones</h3>
          <ul>
            <li v-for="curso in cursos" :key="curso">{{ curso }}</li>
          </ul>
        </section>

        <section>
          <h3>Referencias</h3>
          <p>{{ referencias }}</p>
        </section>
      </main>

      <footer>© {{ new Date().getFullYear() }} - Curriculum Vitae</footer>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      datosPersonales: {
        nombre: 'Melanie Anchundia',
        titulo: 'Estudiante de Tecnología de la Información',
        foto: '/foto formal.jpg',
        cedula: '1314408301',
        nacionalidad: 'Ecuatoriana',
        fechaNacimiento: '09/06/2005',
        lugarNacimiento: 'Manta',
        direccion: 'Ecuador – Montecristi – Los Bajos',
        estadoCivil: 'Soltera',
      },
      perfilProfesional:
        'Estudiante de Tecnología de la Información con conocimientos en desarrollo de sistemas y programación orientada a objetos.',
      habilidades: [
        'Trabajo en equipo',
        'Responsabilidad',
        'Organización',
        'Comunicación efectiva',
      ],
      idiomas: ['Español – Nativo'],
      contacto: {
        email: 'melanieanchundia@gmail.com',
        telefono: '0963385587',
        ubicacion: 'Manabí – Ecuador',
      },
      objetivoProfesional:
        'Desarrollarme profesionalmente en el área de Tecnología de la Información, aplicando mis conocimientos en desarrollo de sistemas y fortaleciendo mis habilidades técnicas y personales.',
      formacionAcademica: [
        {
          titulo: 'Bachiller de la República del Ecuador',
          institucion: 'Unidad Educativa Dr. Daniel Acosta Rosales (UEDAR)',
        },
        {
          titulo: 'Tecnología de la Información',
          institucion: 'Universidad Laica Eloy Alfaro de Manabí (ULEAM)',
        },
      ],
      experiencia: [
        {
          puesto: 'Emprendimiento en sublimación y confecciones',
          descripcion: 'Atención al cliente, gestión de pedidos y producción.',
        },
      ],
      proyectosAcademicos: [
        'Sistema de gestión de restaurantes en TypeScript',
        'Aplicación web para control de citas',
        'Proyecto académico con orientación a objetos',
      ],
      habilidadesTecnicas: [
        'Programación orientada a objetos',
        'Diseño de interfaces web',
        'Control de versiones con Git',
        'Uso de TypeScript y JavaScript',
      ],
      conocimientosTecnicos: [
        'HTML, CSS, JavaScript',
        'TypeScript',
        'Git y GitHub',
        'Desarrollo de sistemas',
      ],
      cursos: [
        'Introducción a HTML y CSS',
        'Fundamentos de JavaScript',
        'Git y GitHub para principiantes',
      ],
      referencias: 'Disponibles a solicitud',
    }
  },
  methods: {
    verTitulo() {
      window.open('/CertificadoTituloEnLinea.pdf', '_blank')
    },
    imprimirCV() {
      window.print()
    },
  },
}
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', Arial, sans-serif;
}

.app-container {
  background: #f0f2f5;
  display: flex;
  justify-content: center;
  padding: 30px;
  min-height: 100vh;
}

.cv {
  width: 900px;
  background: #111827;
  color: white;
  border-radius: 12px;
  overflow: hidden;
  display: grid;
  grid-template-columns: 300px 1fr;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.4);
}

/* HEADER */
.header {
  grid-column: 1 / 3;
  background: linear-gradient(90deg, #6a11cb, #2575fc);
  display: flex;
  align-items: center;
  padding: 30px;
}

/* FOTO */
.photo {
  width: 130px;
  height: 130px;
  border-radius: 50%;
  border: 5px solid white;
  overflow: hidden;
  margin-right: 25px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
}

.photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* HEADER INFO */
.header h1 {
  font-size: 32px;
}

.header p {
  font-size: 16px;
  opacity: 0.9;
}

/* SIDEBAR */
.sidebar {
  background: linear-gradient(180deg, #6a11cb, #2575fc);
  padding: 25px;
}

.sidebar section {
  margin-bottom: 20px;
}

.sidebar h3 {
  border-bottom: 1px solid rgba(255, 255, 255, 0.3);
  margin-bottom: 8px;
}

.sidebar ul {
  list-style: none;
}

.sidebar li {
  margin: 6px 0;
  font-size: 14px;
}

/* CONTENT */
.content {
  padding: 25px;
}

.content section {
  margin-bottom: 20px;
}

.content h3 {
  border-bottom: 1px solid #374151;
  margin-bottom: 8px;
}

.content p,
.content li {
  font-size: 14px;
  line-height: 1.6;
}

/* BOTONES */
.acciones {
  display: flex;
  gap: 15px;
}

.acciones button {
  background: linear-gradient(90deg, #6a11cb, #2575fc);
  color: white;
  border: none;
  padding: 10px 18px;
  border-radius: 8px;
  cursor: pointer;
  transition: opacity 0.3s;
}

.acciones button:hover {
  opacity: 0.9;
}

/* FOOTER */
footer {
  grid-column: 1 / 3;
  text-align: center;
  padding: 10px;
  background: #020617;
  font-size: 12px;
  color: #9ca3af;
}

/* RESPONSIVE */
@media (max-width: 768px) {
  .cv {
    grid-template-columns: 1fr;
    width: 100%;
  }

  .header {
    grid-column: 1;
    flex-direction: column;
    text-align: center;
  }

  .photo {
    margin-right: 0;
    margin-bottom: 15px;
  }

  .acciones {
    flex-direction: column;
  }
}

/* PRINT */
@media print {
  .acciones {
    display: none;
  }

  .app-container {
    background: white;
  }

  .cv {
    box-shadow: none;
  }
}
</style>
