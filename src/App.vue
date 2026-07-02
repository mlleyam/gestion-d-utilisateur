<template>
  <div class="container">
    <h1>Gestion des étudiants </h1>

    <!-- FORMULAIRE D'INSCRIPTION / MODIFICATION -->
    <form @submit.prevent="enregistrerUtilisateur" class="form">
      <h2>{{ modeEdition ? "Modifier l'utilisateur" : "Nouvel utilisateur" }}</h2>

      <div class="champ">
        <label>Nom</label>
        <input type="text" v-model="formulaire.nom" required />
      </div>

      <div class="champ">
        <label>Prénom</label>
        <input type="text" v-model="formulaire.prenom" required />
      </div>

      <div class="champ">
        <label>Âge</label>
        <input type="number" v-model.number="formulaire.age" min="15" max="60" required />
      </div>

      <div class="champ">
        <label>Filière</label>
        <select v-model="formulaire.filiere" required>
          <option value="" disabled>-- Choisir --</option>
          <option value="MIS">Management Information Systems</option>
          <option value="Comptabilité">Comptabilité</option>
          <option value="Informatique">Informatique</option>
          <option value="Anglais">Anglais</option>
          <option value="Autre">Autre</option>
        </select>
      </div>

      <div class="champ">
        <label>Classe</label>
        <select v-model="formulaire.classe" required>
          <option value="" disabled>-- Choisir --</option>
          <option value="L1">Licence 1</option>
          <option value="L2">Licence 2</option>
          <option value="L3">Licence 3</option>
          <option value="M1">Master 1</option>
          <option value="M2">Master 2</option>
        </select>
      </div>

      <div class="champ">
        <label>Année en cours</label>
        <select v-model="formulaire.anneeEnCours" required>
          <option value="" disabled>-- Choisir --</option>
          <option value="2024-2025">2024-2025</option>
          <option value="2025-2026">2025-2026</option>
          <option value="2026-2027">2026-2027</option>
        </select>
      </div>

      <div class="champ">
        <label>Genre</label>
        <div class="radio-group">
          <label>
            <input type="radio" value="Femme" v-model="formulaire.genre" required />
            Femme
          </label>
          <label>
            <input type="radio" value="Homme" v-model="formulaire.genre" />
            Homme
          </label>
        </div>
      </div>

      <div class="boutons">
        <button type="submit">{{ modeEdition ? "Enregistrer les modifications" : "S'inscrire" }}</button>
        <button type="button" v-if="modeEdition" @click="annulerEdition" class="btn-annuler">
          Annuler
        </button>
      </div>
    </form>

    <!-- LISTE DES UTILISATEURS -->
    <div class="liste">
      <h2>Utilisateurs enregistrés ({{ utilisateursFiltres.length }})</h2>

      <!-- BARRE DE RECHERCHE -->
      <div class="recherche">
        <input
          type="text"
          v-model="texteRecherche"
          placeholder="Rechercher par nom, prénom, filière, classe..."
        />
      </div>

      <p v-if="utilisateursFiltres.length === 0" class="vide">Aucun utilisateur trouvé.</p>

      <table v-else>
        <thead>
          <tr>
            <th>Nom</th>
            <th>Prénom</th>
            <th>Âge</th>
            <th>Filière</th>
            <th>Classe</th>
            <th>Année</th>
            <th>Genre</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="utilisateur in utilisateursFiltres" :key="utilisateur.id">
            <td>{{ utilisateur.nom }}</td>
            <td>{{ utilisateur.prenom }}</td>
            <td>{{ utilisateur.age }}</td>
            <td>{{ utilisateur.filiere }}</td>
            <td>{{ utilisateur.classe }}</td>
            <td>{{ utilisateur.anneeEnCours }}</td>
            <td>{{ utilisateur.genre }}</td>
            <td class="actions">
              <button @click="modifierUtilisateur(utilisateur)" class="btn-modifier">
                Modifier
              </button>
              <button @click="supprimerUtilisateur(utilisateur.id)" class="btn-supprimer">
                Supprimer
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from "vue";

export default {
  name: "App",
  setup() {
    // Liste réactive des utilisateurs
    const utilisateurs = ref([]);

    // Texte tapé dans la barre de recherche
    const texteRecherche = ref("");

    // Formulaire réactif (vide au départ)
    const formulaire = ref({
      nom: "",
      prenom: "",
      age: "",
      filiere: "",
      classe: "",
      anneeEnCours: "",
      genre: "",
    });

    // Indique si on est en train de modifier un utilisateur existant
    const modeEdition = ref(false);
    const idEnCours = ref(null);

    // Au chargement de la page : on récupère les utilisateurs sauvegardés
    onMounted(() => {
      const donnees = localStorage.getItem("utilisateurs");
      if (donnees) {
        utilisateurs.value = JSON.parse(donnees);
      }
    });

    // Chaque fois que la liste change, on la sauvegarde automatiquement
    watch(
      utilisateurs,
      (nouvelleValeur) => {
        localStorage.setItem("utilisateurs", JSON.stringify(nouvelleValeur));
      },
      { deep: true }
    );

    // Liste filtrée selon le texte recherché (nom, prénom, filière, classe)
    const utilisateursFiltres = computed(() => {
      const recherche = texteRecherche.value.toLowerCase().trim();

      if (!recherche) {
        return utilisateurs.value;
      }

      return utilisateurs.value.filter((u) => {
        return (
          u.nom.toLowerCase().includes(recherche) ||
          u.prenom.toLowerCase().includes(recherche) ||
          u.filiere.toLowerCase().includes(recherche) ||
          u.classe.toLowerCase().includes(recherche) ||
          u.anneeEnCours.toLowerCase().includes(recherche)
        );
      });
    });

    // Réinitialise le formulaire
    function reinitialiserFormulaire() {
      formulaire.value = {
        nom: "",
        prenom: "",
        age: "",
        filiere: "",
        classe: "",
        anneeEnCours: "",
        genre: "",
      };
      modeEdition.value = false;
      idEnCours.value = null;
    }

    // Enregistrer (ajout OU modification selon le mode)
    function enregistrerUtilisateur() {
      if (modeEdition.value) {
        // Modification : on retrouve l'utilisateur et on met à jour ses infos
        const index = utilisateurs.value.findIndex((u) => u.id === idEnCours.value);
        if (index !== -1) {
          utilisateurs.value[index] = {
            id: idEnCours.value,
            ...formulaire.value,
          };
        }
      } else {
        // Ajout d'un nouvel utilisateur
        utilisateurs.value.push({
          id: Date.now(),
          ...formulaire.value,
        });
      }

      reinitialiserFormulaire();
    }

    // Pré-remplir le formulaire avec les données d'un utilisateur à modifier
    function modifierUtilisateur(utilisateur) {
      formulaire.value = { ...utilisateur };
      modeEdition.value = true;
      idEnCours.value = utilisateur.id;
    }

    // Annuler la modification en cours
    function annulerEdition() {
      reinitialiserFormulaire();
    }

    // Supprimer un utilisateur
    function supprimerUtilisateur(id) {
      utilisateurs.value = utilisateurs.value.filter((u) => u.id !== id);
    }

    return {
      utilisateurs,
      utilisateursFiltres,
      texteRecherche,
      formulaire,
      modeEdition,
      enregistrerUtilisateur,
      modifierUtilisateur,
      annulerEdition,
      supprimerUtilisateur,
    };
  },
};
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #2c3e50;
}

.form {
  background: #f4f4f4;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 30px;
}

.champ {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

.champ label {
  font-weight: bold;
  margin-bottom: 5px;
}

.champ input,
.champ select {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.radio-group {
  display: flex;
  gap: 20px;
}

.radio-group label {
  font-weight: normal;
  display: flex;
  align-items: center;
  gap: 5px;
}

.boutons {
  display: flex;
  gap: 10px;
}

button {
  padding: 10px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

button[type="submit"] {
  background-color: #2c3e50;
  color: white;
}

.btn-annuler {
  background-color: #ccc;
}

.recherche {
  margin-bottom: 15px;
}

.recherche input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}

.liste table {
  width: 100%;
  border-collapse: collapse;
}

.liste th,
.liste td {
  border: 1px solid #ddd;
  padding: 10px;
  text-align: left;
}

.liste th {
  background-color: #2c3e50;
  color: white;
}

.btn-modifier {
  background-color: #f0ad4e;
  color: white;
  margin-right: 5px;
}

.btn-supprimer {
  background-color: #d9534f;
  color: white;
}

.vide {
  color: #888;
  font-style: italic;
}
</style>