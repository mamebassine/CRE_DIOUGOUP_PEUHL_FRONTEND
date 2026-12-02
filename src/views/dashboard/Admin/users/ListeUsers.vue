
<template>
    <div class="users-page">

        <!-- EN-TÊTE -->
        <div class="page-header">
            <div>
                <h1>Gestion des utilisateurs</h1>
                <p>Consultez et gérez les comptes utilisateurs du CRE.</p>
            </div>

            <button class="btn-primary" @click="ouvrirAjout">
                <i class="fas fa-plus"></i>
                Ajouter un utilisateur
            </button>
        </div>

        <!-- MESSAGES -->
        <div v-if="successMessage" class="alert alert-success">
            <i class="fas fa-check-circle"></i>
            {{ successMessage }}
            <button @click="successMessage = ''">&times;</button>
        </div>

        <div v-if="errorMessage" class="alert alert-error">
            <i class="fas fa-exclamation-circle"></i>
            {{ errorMessage }}
            <button @click="errorMessage = ''">&times;</button>
        </div>

        <!-- STATISTIQUES -->
        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-icon blue">
                    <i class="fas fa-users"></i>
                </div>
                <div>
                    <p>Total utilisateurs</p>
                    <h2>{{ pagination.total }}</h2>
                </div>
            </div>

            <div class="stat-card">
                <div class="stat-icon green">
                    <i class="fas fa-user-check"></i>
                </div>
                <div>
                    <p>Comptes actifs affichés</p>
                    <h2>{{ utilisateursActifs }}</h2>
                </div>
            </div>

            <div class="stat-card">
                <div class="stat-icon orange">
                    <i class="fas fa-user-clock"></i>
                </div>
                <div>
                    <p>Comptes inactifs affichés</p>
                    <h2>{{ utilisateursInactifs }}</h2>
                </div>
            </div>

            <div class="stat-card">
                <div class="stat-icon purple">
                    <i class="fas fa-user-shield"></i>
                </div>
                <div>
                    <p>Administrateurs affichés</p>
                    <h2>{{ nombreAdmins }}</h2>
                </div>
            </div>
        </div>

        <!-- RECHERCHE ET FILTRES -->
        <div class="filter-card">
            <div class="search-box">
                <i class="fas fa-search"></i>
                <input
                    v-model="filters.search"
                    type="text"
                    placeholder="Rechercher par nom, prénom ou email..."
                    @keyup.enter="chargerUtilisateurs(1)"
                >
                <button @click="chargerUtilisateurs(1)">
                    Rechercher
                </button>
            </div>

            <div class="filter-selects">
                <select
                    v-model="filters.role"
                    @change="chargerUtilisateurs(1)"
                >
                    <option value="">Tous les rôles</option>
                    <option value="admin">Administrateur</option>
                    <option value="gestionnaire">Gestionnaire</option>
                    <option value="apprenant">Apprenant</option>
                </select>

                <select
                    v-model="filters.is_active"
                    @change="chargerUtilisateurs(1)"
                >
                    <option value="">Tous les statuts</option>
                    <option value="1">Actifs</option>
                    <option value="0">Inactifs</option>
                </select>

                <button class="btn-reset" @click="reinitialiserFiltres">
                    <i class="fas fa-undo"></i>
                    Réinitialiser
                </button>
            </div>
        </div>

        <!-- TABLEAU -->
        <div class="table-card">

            <div class="table-header">
                <div>
                    <h3>Liste des utilisateurs</h3>
                    <p>Gestion des comptes et des accès</p>
                </div>

                <button
                    class="btn-refresh"
                    @click="chargerUtilisateurs(pagination.current_page)"
                >
                    <i class="fas fa-sync-alt"></i>
                    Actualiser
                </button>
            </div>

            <div v-if="loading" class="loading">
                <i class="fas fa-spinner fa-spin"></i>
                Chargement des utilisateurs...
            </div>

            <div v-else-if="utilisateurs.length === 0" class="empty-state">
                <i class="fas fa-users"></i>
                <h3>Aucun utilisateur trouvé</h3>
                <p>Aucun compte ne correspond à votre recherche.</p>
            </div>

            <div v-else class="table-responsive">
                <table>
                    <thead>
                        <tr>
                            <th>Utilisateur</th>
                            <th>Email</th>
                            <th>Téléphone</th>
                            <th>Rôle</th>
                            <th>Statut</th>
                            <th>Date de création</th>
                            <th class="actions-column">Actions</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr v-for="user in utilisateurs" :key="user.id">

                            <td>
                                <div class="user-info">
                                    <div class="avatar">
                                        <img
                                            v-if="user.photo"
                                            :src="photoUrl(user.photo)"
                                            alt="Photo utilisateur"
                                        >
                                        <span v-else>
                                            {{ initiales(user) }}
                                        </span>
                                    </div>

                                    <div>
                                        <strong>
                                            {{ user.prenom }} {{ user.nom }}
                                        </strong>
                                        <small>ID : {{ user.id }}</small>
                                    </div>
                                </div>
                            </td>

                            <td>{{ user.email }}</td>

                            <td>{{ user.telephone || 'Non renseigné' }}</td>

                            <td>
                                <span :class="['role-badge', 'role-' + user.role]">
                                    {{ libelleRole(user.role) }}
                                </span>
                            </td>

                            <td>
                                <span
                                    :class="[
                                        'status-badge',
                                        user.is_active ? 'active' : 'inactive'
                                    ]"
                                >
                                    {{ user.is_active ? 'Actif' : 'Inactif' }}
                                </span>
                            </td>

                            <td>{{ formaterDate(user.created_at) }}</td>

                            <td>
                                <div class="action-buttons">

                                    <button
                                        class="action-btn view"
                                        title="Voir les détails"
                                        @click="voirUtilisateur(user)"
                                    >
                                        <i class="fas fa-eye"></i>
                                    </button>

                                    <button
                                        class="action-btn edit"
                                        title="Modifier"
                                        @click="ouvrirModification(user)"
                                    >
                                        <i class="fas fa-edit"></i>
                                    </button>

                                    <button
                                        class="action-btn toggle"
                                        :title="user.is_active ? 'Désactiver' : 'Activer'"
                                        @click="changerStatut(user)"
                                    >
                                        <i :class="user.is_active ? 'fas fa-lock' : 'fas fa-lock-open'"></i>
                                    </button>

                                    <button
                                        class="action-btn delete"
                                        title="Supprimer"
                                        @click="supprimerUtilisateur(user)"
                                    >
                                        <i class="fas fa-trash"></i>
                                    </button>

                                </div>
                            </td>

                        </tr>
                    </tbody>
                </table>
            </div>

            <!-- PAGINATION -->
            <div v-if="pagination.last_page > 1" class="pagination">
                <span>
                    Page {{ pagination.current_page }} sur {{ pagination.last_page }}
                    — {{ pagination.total }} utilisateurs
                </span>

                <div class="pagination-buttons">
                    <button
                        :disabled="pagination.current_page <= 1"
                        @click="chargerUtilisateurs(pagination.current_page - 1)"
                    >
                        <i class="fas fa-chevron-left"></i>
                    </button>

                    <button
                        :disabled="pagination.current_page >= pagination.last_page"
                        @click="chargerUtilisateurs(pagination.current_page + 1)"
                    >
                        <i class="fas fa-chevron-right"></i>
                    </button>
                </div>
            </div>

        </div>

        <!-- MODALE AJOUT / MODIFICATION -->
        <Teleport to="body">
            <div
                v-if="showFormModal"
                class="users-modal-overlay"
                @click.self="fermerModal"
            >

                <div class="users-modal-panel">

                    <div class="users-modal-header">
                        <div>
                            <h2>
                                {{ modeEdition ? 'Modifier un utilisateur' : 'Ajouter un utilisateur' }}
                            </h2>
                            <p>
                                {{ modeEdition
                                    ? 'Modifiez les informations du compte.'
                                    : 'Renseignez les informations du nouvel utilisateur.'
                                }}
                            </p>
                        </div>

                        <button
                            class="users-modal-close"
                            type="button"
                            @click="fermerModal"
                        >
                            &times;
                        </button>
                    </div>

                    <form @submit.prevent="enregistrerUtilisateur">

                        <div class="form-grid">

                            <div class="form-group">
                                <label>Nom <span>*</span></label>
                                <input
                                    v-model.trim="form.nom"
                                    type="text"
                                    placeholder="Nom"
                                    required
                                >
                            </div>

                            <div class="form-group">
                                <label>Prénom <span>*</span></label>
                                <input
                                    v-model.trim="form.prenom"
                                    type="text"
                                    placeholder="Prénom"
                                    required
                                >
                            </div>

                            <div class="form-group">
                                <label>Email <span>*</span></label>
                                <input
                                    v-model.trim="form.email"
                                    type="email"
                                    placeholder="exemple@email.com"
                                    required
                                >
                            </div>

                            <div class="form-group">
                                <label>Téléphone</label>
                                <input
                                    v-model.trim="form.telephone"
                                    type="text"
                                    placeholder="Téléphone"
                                >
                            </div>

                            <div class="form-group full-width">
                                <label>
                                    Mot de passe
                                    <span v-if="!modeEdition">*</span>
                                </label>

                                <input
                                    v-model="form.password"
                                    type="password"
                                    :placeholder="modeEdition
                                        ? 'Laisser vide pour conserver le mot de passe'
                                        : 'Minimum 6 caractères'"
                                    :required="!modeEdition"
                                    minlength="6"
                                >

                                <small v-if="modeEdition">
                                    Laissez vide si vous ne souhaitez pas le modifier.
                                </small>
                            </div>

                            <div class="form-group">
                                <label>Rôle <span>*</span></label>
                                <select v-model="form.role" required>
                                    <option value="admin">Administrateur</option>
                                    <option value="gestionnaire">Gestionnaire</option>
                                    <option value="apprenant">Apprenant</option>
                                </select>
                            </div>

                            <div class="form-group">
                                <label>Statut du compte</label>
                                <select v-model="form.is_active">
                                    <option :value="true">Actif</option>
                                    <option :value="false">Inactif</option>
                                </select>
                            </div>

                        </div>

                        <div v-if="formError" class="form-error">
                            {{ formError }}
                        </div>

                        <div class="users-modal-footer">
                            <button
                                type="button"
                                class="btn-cancel"
                                @click="fermerModal"
                            >
                                Annuler
                            </button>

                            <button
                                type="submit"
                                class="btn-primary"
                                :disabled="saving"
                            >
                                <i v-if="saving" class="fas fa-spinner fa-spin"></i>
                                <i v-else class="fas fa-save"></i>

                                {{ saving
                                    ? 'Enregistrement...'
                                    : modeEdition ? 'Enregistrer les modifications' : 'Créer le compte'
                                }}
                            </button>
                        </div>

                    </form>

                </div>
            </div>
        </Teleport>

        <!-- MODALE DÉTAILS -->
        <Teleport to="body">
            <div
                v-if="showDetailsModal"
                class="users-modal-overlay"
                @click.self="showDetailsModal = false"
            >

                <div class="users-modal-panel users-details-modal">

                    <div class="users-modal-header">
                        <div>
                            <h2>Détails de l'utilisateur</h2>
                            <p>Informations du compte sélectionné.</p>
                        </div>

                        <button
                            class="users-modal-close"
                            type="button"
                            @click="showDetailsModal = false"
                        >
                            &times;
                        </button>
                    </div>

                    <div v-if="selectedUser" class="details-content">

                        <div class="details-avatar">
                            <img
                                v-if="selectedUser.photo"
                                :src="photoUrl(selectedUser.photo)"
                                alt="Photo utilisateur"
                            >
                            <span v-else>{{ initiales(selectedUser) }}</span>
                        </div>

                        <h3>
                            {{ selectedUser.prenom }} {{ selectedUser.nom }}
                        </h3>

                        <p class="details-role">
                            {{ libelleRole(selectedUser.role) }}
                        </p>

                        <div class="details-list">
                            <div>
                                <span>Identifiant</span>
                                <strong>{{ selectedUser.id }}</strong>
                            </div>

                            <div>
                                <span>Email</span>
                                <strong>{{ selectedUser.email }}</strong>
                            </div>

                            <div>
                                <span>Téléphone</span>
                                <strong>{{ selectedUser.telephone || 'Non renseigné' }}</strong>
                            </div>

                            <div>
                                <span>Statut</span>
                                <strong>{{ selectedUser.is_active ? 'Actif' : 'Inactif' }}</strong>
                            </div>

                            <div>
                                <span>Date de création</span>
                                <strong>{{ formaterDate(selectedUser.created_at) }}</strong>
                            </div>
                        </div>

                        <button
                            class="btn-primary details-close"
                            @click="showDetailsModal = false"
                        >
                            Fermer
                        </button>

                    </div>
                </div>
            </div>
        </Teleport>

    </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from "vue";
import api from "@/api/api";

/* ==============================
   VARIABLES
============================== */

const utilisateurs = ref([]);
const loading = ref(false);
const saving = ref(false);

const successMessage = ref("");
const errorMessage = ref("");
const formError = ref("");

const showFormModal = ref(false);
const showDetailsModal = ref(false);

const modeEdition = ref(false);
const selectedUser = ref(null);

const filters = reactive({
    search: "",
    role: "",
    is_active: ""
});

const pagination = reactive({
    current_page: 1,
    last_page: 1,
    total: 0
});

const form = reactive({
    nom: "",
    prenom: "",
    email: "",
    telephone: "",
    password: "",
    role: "apprenant",
    is_active: true
});

/* ==============================
   STATISTIQUES
============================== */

const utilisateursActifs = computed(() =>
    utilisateurs.value.filter(user => user.is_active).length
);

const utilisateursInactifs = computed(() =>
    utilisateurs.value.filter(user => !user.is_active).length
);

const nombreAdmins = computed(() =>
    utilisateurs.value.filter(user => user.role === "admin").length
);

/* ==============================
   CHARGER LES UTILISATEURS
============================== */

const chargerUtilisateurs = async (page = 1) => {
    loading.value = true;
    errorMessage.value = "";

    try {
        const params = {
            page,
            search: filters.search,
            role: filters.role
        };

        if (filters.is_active !== "") {
            params.is_active = filters.is_active;
        }

        const response = await api.get("/auth/users", { params });

        const paginationData = response.data.data;

        utilisateurs.value = Array.isArray(paginationData.data)
            ? paginationData.data
            : [];

        pagination.current_page = paginationData.current_page || 1;
        pagination.last_page = paginationData.last_page || 1;
        pagination.total = paginationData.total ?? utilisateurs.value.length;

    } catch (error) {
        console.error("Erreur chargement utilisateurs :", error);

        utilisateurs.value = [];
        pagination.total = 0;

        errorMessage.value =
            error.response?.data?.message ||
            "Impossible de charger les utilisateurs.";

    } finally {
        loading.value = false;
    }
};

/* ==============================
   RÉINITIALISER LES FILTRES
============================== */

const reinitialiserFiltres = () => {
    filters.search = "";
    filters.role = "";
    filters.is_active = "";

    chargerUtilisateurs(1);
};

/* ==============================
   INITIALISER LE FORMULAIRE
============================== */

const reinitialiserFormulaire = () => {
    form.nom = "";
    form.prenom = "";
    form.email = "";
    form.telephone = "";
    form.password = "";
    form.role = "apprenant";
    form.is_active = true;

    formError.value = "";
};

/* ==============================
   OUVRIR AJOUT
============================== */

const ouvrirAjout = () => {
    modeEdition.value = false;
    selectedUser.value = null;
    reinitialiserFormulaire();
    showFormModal.value = true;
};

/* ==============================
   OUVRIR MODIFICATION
============================== */

const ouvrirModification = (user) => {
    modeEdition.value = true;
    selectedUser.value = user;

    form.nom = user.nom || "";
    form.prenom = user.prenom || "";
    form.email = user.email || "";
    form.telephone = user.telephone || "";
    form.password = "";
    form.role = user.role || "apprenant";
    form.is_active = Boolean(user.is_active);

    formError.value = "";
    showFormModal.value = true;
};

/* ==============================
   FERMER MODALE
============================== */

const fermerModal = () => {
    showFormModal.value = false;
    reinitialiserFormulaire();
};

/* ==============================
   AJOUTER / MODIFIER
============================== */

const enregistrerUtilisateur = async () => {
    saving.value = true;
    formError.value = "";
    successMessage.value = "";
    errorMessage.value = "";

    try {
        const donnees = {
            nom: form.nom,
            prenom: form.prenom,
            email: form.email,
            telephone: form.telephone || null,
            role: form.role,
            is_active: form.is_active
        };

        if (form.password) {
            donnees.password = form.password;
        }

        if (modeEdition.value && selectedUser.value) {
            await api.put(
                `/auth/users/${selectedUser.value.id}`,
                donnees
            );

            successMessage.value =
                "Les informations de l'utilisateur ont été modifiées.";

        } else {
            await api.post("/auth/users", donnees);

            successMessage.value =
                "Le nouvel utilisateur a été créé avec succès.";
        }

        fermerModal();
        await chargerUtilisateurs(pagination.current_page);

    } catch (error) {
        console.error("Erreur enregistrement :", error);

        const errors = error.response?.data?.errors;

        if (errors) {
            formError.value = Object.values(errors).flat().join(" ");
        } else {
            formError.value =
                error.response?.data?.message ||
                "Une erreur est survenue pendant l'enregistrement.";
        }

    } finally {
        saving.value = false;
    }
};

/* ==============================
   VOIR LES DÉTAILS
============================== */

const voirUtilisateur = (user) => {
    selectedUser.value = user;
    showDetailsModal.value = true;
};

/* ==============================
   ACTIVER / DÉSACTIVER
============================== */

const changerStatut = async (user) => {
    const action = user.is_active ? "désactiver" : "activer";

    if (!confirm(`Voulez-vous vraiment ${action} ce compte ?`)) {
        return;
    }

    errorMessage.value = "";
    successMessage.value = "";

    try {
        await api.put(`/auth/users/${user.id}/toggle-status`);

        successMessage.value = user.is_active
            ? "Le compte a été désactivé."
            : "Le compte a été activé.";

        await chargerUtilisateurs(pagination.current_page);

    } catch (error) {
        console.error("Erreur changement statut :", error);

        errorMessage.value =
            error.response?.data?.message ||
            "Impossible de modifier le statut de ce compte.";
    }
};

/* ==============================
   SUPPRIMER UN UTILISATEUR
============================== */

const supprimerUtilisateur = async (user) => {
    const confirmation = confirm(
        `Voulez-vous vraiment supprimer le compte de ${user.prenom} ${user.nom} ? Cette opération est irréversible.`
    );

    if (!confirmation) {
        return;
    }

    errorMessage.value = "";
    successMessage.value = "";

    try {
        await api.delete(`/auth/users/${user.id}`);

        successMessage.value =
            "L'utilisateur a été supprimé avec succès.";

        const page = utilisateurs.value.length === 1 &&
            pagination.current_page > 1
            ? pagination.current_page - 1
            : pagination.current_page;

        await chargerUtilisateurs(page);

    } catch (error) {
        console.error("Erreur suppression :", error);

        errorMessage.value =
            error.response?.data?.message ||
            "Impossible de supprimer cet utilisateur.";
    }
};

/* ==============================
   OUTILS
============================== */

const initiales = (user) => {
    const prenom = user.prenom?.charAt(0) || "";
    const nom = user.nom?.charAt(0) || "";

    return (prenom + nom).toUpperCase() || "U";
};

const libelleRole = (role) => {
    const roles = {
        admin: "Administrateur",
        gestionnaire: "Gestionnaire",
        apprenant: "Apprenant"
    };

    return roles[role] || role;
};

const formaterDate = (date) => {
    if (!date) return "Non renseignée";

    return new Date(date).toLocaleDateString("fr-FR", {
        day: "2-digit",
        month: "2-digit",
        year: "numeric"
    });
};

const photoUrl = (photo) => {
    if (!photo) return "";

    if (photo.startsWith("http")) {
        return photo;
    }

    return `http://127.0.0.1:8000/storage/${photo.replace(/^\/?storage\//, "")}`;
};

/* ==============================
   INITIALISATION
============================== */

onMounted(() => {
    chargerUtilisateurs();
});
</script>

<style scoped>
*,
*::before,
*::after {
    box-sizing: border-box;
}

.users-page {
    width: 100%;
    padding: 25px;
    color: #263445;
    font-family: "Segoe UI", Arial, sans-serif;
}

/* =====================================
   EN-TÊTE
===================================== */

.page-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;
    margin-bottom: 25px;
}

.page-header h1 {
    margin: 0 0 8px;
    color: #173b63;
    font-size: 27px;
    font-weight: 750;
}

.page-header p {
    margin: 0;
    color: #7a8797;
    font-size: 14px;
}

/* =====================================
   BOUTONS
===================================== */

.btn-primary {
    border: none;
    background: linear-gradient(135deg, #3B5998, #2E7D32);
    color: #ffffff;
    padding: 12px 20px;
    border-radius: 10px;
    font-size: 13px;
    font-weight: 650;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 9px;
    transition: 0.25s ease;
}

.btn-primary:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 8px 18px rgba(59, 89, 152, 0.28);
}

.btn-primary:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

/* =====================================
   ALERTES
===================================== */

.alert {
    padding: 13px 16px;
    border-radius: 10px;
    margin-bottom: 18px;
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 14px;
}

.alert button {
    margin-left: auto;
    border: none;
    background: transparent;
    color: inherit;
    font-size: 23px;
    line-height: 1;
    cursor: pointer;
}

.alert-success {
    background: #e8f6ed;
    color: #237a43;
    border: 1px solid #cdebd8;
}

.alert-error {
    background: #fdecec;
    color: #c0392b;
    border: 1px solid #f5cccc;
}

/* =====================================
   STATISTIQUES
===================================== */

.stats-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 17px;
    margin-bottom: 22px;
}

.stat-card {
    background: #ffffff;
    padding: 20px;
    border-radius: 14px;
    display: flex;
    align-items: center;
    gap: 15px;
    box-shadow: 0 3px 14px rgba(0, 0, 0, 0.045);
    border: 1px solid #edf0f4;
    transition: 0.25s ease;
}

.stat-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 10px 22px rgba(15, 23, 42, 0.09);
}

.stat-icon {
    width: 48px;
    height: 48px;
    min-width: 48px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 12px;
    font-size: 19px;
}

.stat-icon.blue {
    color: #3B5998;
    background: #eaf0fc;
}

.stat-icon.green {
    color: #2E7D32;
    background: #e8f5e9;
}

.stat-icon.orange {
    color: #e58b24;
    background: #fff2df;
}

.stat-icon.purple {
    color: #7856b9;
    background: #f0eaff;
}

.stat-card p {
    color: #8793a1;
    font-size: 12px;
    margin: 0 0 6px;
}

.stat-card h2 {
    color: #173b63;
    font-size: 25px;
    margin: 0;
}

/* =====================================
   FILTRES
===================================== */

.filter-card {
    background: #ffffff;
    padding: 20px;
    border: 1px solid #edf0f4;
    border-radius: 14px;
    margin-bottom: 22px;
    box-shadow: 0 3px 14px rgba(0, 0, 0, 0.035);
}

.search-box {
    display: flex;
    align-items: center;
    border: 1px solid #dfe5ec;
    border-radius: 10px;
    overflow: hidden;
    margin-bottom: 15px;
    background: #ffffff;
    transition: 0.2s;
}

.search-box:focus-within {
    border-color: #3B5998;
    box-shadow: 0 0 0 3px rgba(59, 89, 152, 0.12);
}

.search-box > i {
    color: #8793a1;
    padding: 0 13px;
}

.search-box input {
    flex: 1;
    min-width: 0;
    border: none;
    outline: none;
    padding: 13px 5px;
    font-size: 13px;
    background: transparent;
}

.search-box button {
    align-self: stretch;
    padding: 0 22px;
    border: none;
    background: #3B5998;
    color: #ffffff;
    font-weight: 600;
    cursor: pointer;
    transition: 0.2s;
}

.search-box button:hover {
    background: #2E7D32;
}

.filter-selects {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
}

.filter-selects select {
    min-width: 180px;
    padding: 11px 13px;
    border: 1px solid #dfe5ec;
    border-radius: 9px;
    outline: none;
    color: #536174;
    background: #ffffff;
    font-size: 13px;
    cursor: pointer;
}

.filter-selects select:focus {
    border-color: #3B5998;
}

.btn-reset,
.btn-refresh {
    background: #f0f3f7;
    color: #536174;
    border: none;
    padding: 10px 16px;
    border-radius: 9px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    transition: 0.2s;
}

.btn-reset:hover,
.btn-refresh:hover {
    background: #e3e9f1;
    color: #3B5998;
}

/* =====================================
   TABLEAU
===================================== */

.table-card {
    background: #ffffff;
    border: 1px solid #e8edf3;
    border-radius: 14px;
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.045);
    overflow: hidden;
}

.table-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px;
    padding: 20px 22px;
    border-bottom: 1px solid #edf0f4;
}

.table-header h3 {
    margin: 0 0 5px;
    font-size: 17px;
    font-weight: 700;
    color: #173b63;
}

.table-header p {
    margin: 0;
    font-size: 12px;
    color: #8994a2;
}

.table-responsive {
    width: 100%;
    overflow-x: auto;
}

/* Le navigateur répartit la place selon le contenu de chaque colonne */

table {
    width: 100%;
    table-layout: auto;
    border-collapse: collapse;
}

thead {
    background: #173b63;
}

th {
    text-align: left;
    padding: 13px 8px;
    color: #ffffff;
    font-size: 10.5px;
    font-weight: 700;
    letter-spacing: 0.03em;
    line-height: 1.35;
    text-transform: uppercase;
}

td {
    padding: 12px 8px;
    border-top: 1px solid #edf0f4;
    color: #526477;
    font-size: 12px;
    line-height: 1.4;
    vertical-align: middle;
}

th:first-child,
td:first-child {
    padding-left: 16px;
}

th:last-child,
td:last-child {
    padding-right: 16px;
}

tbody tr {
    transition: background 0.2s;
}

tbody tr:hover {
    background: #f5f9fd;
}

/* Utilisateur : le nom peut passer à la ligne si la place manque */

td:nth-child(1) {
    min-width: 130px;
}

/* Email : ne se coupe que si la place manque vraiment */

td:nth-child(2) {
    overflow-wrap: anywhere;
}

/* Téléphone, rôle, statut, date et actions ne se coupent jamais */

td:nth-child(3),
td:nth-child(4),
td:nth-child(5),
td:nth-child(6),
td:nth-child(7) {
    white-space: nowrap;
}

.actions-column {
    text-align: center;
}

/* Utilisateur */

.user-info {
    display: flex;
    align-items: center;
    gap: 9px;
}

.user-info > div:last-child {
    min-width: 0;
}

.user-info strong {
    display: block;
    color: #263f5b;
    font-size: 12.5px;
    font-weight: 700;
    line-height: 1.3;
}

.user-info small {
    display: block;
    color: #9aa4b1;
    margin-top: 2px;
    font-size: 10.5px;
}

.avatar {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    overflow: hidden;
    background: #eaf0fc;
    color: #3B5998;
    border: 2px solid #ffffff;
    box-shadow: 0 2px 8px rgba(59, 89, 152, 0.18);
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 12px;
    font-weight: 700;
    flex-shrink: 0;
}

.avatar img,
.details-avatar img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* Pastilles rôle et statut */

.role-badge,
.status-badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 5px 9px;
    border-radius: 20px;
    font-size: 10.5px;
    font-weight: 700;
    white-space: nowrap;
}

.status-badge::before {
    content: "";
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: currentColor;
}

.role-admin {
    background: #eaefff;
    color: #3B5998;
}

.role-gestionnaire {
    background: #e8f5e9;
    color: #2E7D32;
}

.role-apprenant {
    background: #fff3e0;
    color: #b87518;
}

.status-badge.active {
    background: #e5f6eb;
    color: #248347;
}

.status-badge.inactive {
    background: #fdeaea;
    color: #c0392b;
}

/* Actions */

.action-buttons {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 4px;
}

.action-btn {
    width: 28px;
    height: 28px;
    border: none;
    border-radius: 8px;
    font-size: 11.5px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    transition: 0.2s ease;
}

.action-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 12px rgba(0, 0, 0, 0.12);
}

.action-btn.view {
    background: #eaf0fc;
    color: #3B5998;
}

.action-btn.edit {
    background: #fff3e0;
    color: #d58b21;
}

.action-btn.toggle {
    background: #e8f5e9;
    color: #2E7D32;
}

.action-btn.delete {
    background: #fdeaea;
    color: #c0392b;
}

/* Chargement et état vide */

.loading,
.empty-state {
    padding: 55px 20px;
    text-align: center;
    color: #8994a2;
}

.loading i {
    margin-right: 8px;
    color: #3B5998;
}

.empty-state i {
    font-size: 38px;
    color: #b9c3d0;
}

.empty-state h3 {
    color: #536174;
    margin: 12px 0 7px;
}

.empty-state p {
    margin: 0;
    font-size: 13px;
}

/* Pagination */

.pagination {
    padding: 17px 22px;
    border-top: 1px solid #edf0f4;
    background: #fafbfd;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 15px;
    color: #7e8998;
    font-size: 12.5px;
}

.pagination-buttons {
    display: flex;
    gap: 8px;
}

.pagination-buttons button {
    width: 36px;
    height: 36px;
    border: 1px solid #dfe5ec;
    background: #ffffff;
    color: #3B5998;
    border-radius: 9px;
    cursor: pointer;
    transition: 0.2s;
}

.pagination-buttons button:hover:not(:disabled) {
    background: #3B5998;
    color: #ffffff;
    border-color: #3B5998;
}

.pagination-buttons button:disabled {
    opacity: 0.4;
    cursor: not-allowed;
}

/* =====================================
   FENÊTRES (AJOUT, MODIFICATION, DÉTAILS)
===================================== */

.users-modal-overlay {
    position: fixed;
    inset: 0;
    z-index: 99999;
    background: rgba(15, 23, 42, 0.6);
    backdrop-filter: blur(4px);
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    overflow-y: auto;
}

.users-modal-panel {
    position: relative;
    display: flex;
    flex-direction: column;
    flex: 0 0 auto;
    width: 100%;
    max-width: 680px;
    max-height: calc(100dvh - 40px);
    margin: auto;
    background: #ffffff;
    border-radius: 18px;
    box-shadow: 0 25px 60px rgba(15, 23, 42, 0.35);
    overflow: hidden;
    animation: modalIn 0.28s ease;
}

@keyframes modalIn {
    from {
        opacity: 0;
        transform: translateY(16px) scale(0.98);
    }

    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

.users-modal-header {
    position: relative;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 14px;
    padding: 24px 28px;
    background: linear-gradient(135deg, #3B5998 0%, #2d4579 55%, #2E7D32 140%);
    color: #ffffff;
    overflow: hidden;
    flex-shrink: 0;
}

.users-modal-header::after {
    content: "";
    position: absolute;
    top: -45px;
    right: -35px;
    width: 140px;
    height: 140px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.08);
    pointer-events: none;
}

.users-modal-header > div {
    position: relative;
    z-index: 1;
    min-width: 0;
}

.users-modal-header h2 {
    color: #ffffff;
    font-size: 20px;
    font-weight: 700;
    margin: 0 0 6px;
}

.users-modal-header p {
    color: rgba(255, 255, 255, 0.82);
    font-size: 13px;
    margin: 0;
    line-height: 1.5;
}

.users-modal-close {
    position: relative;
    z-index: 1;
    border: none;
    background: rgba(255, 255, 255, 0.18);
    color: #ffffff;
    width: 38px;
    height: 38px;
    border-radius: 50%;
    font-size: 24px;
    line-height: 1;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    transition: 0.25s ease;
}

.users-modal-close:hover {
    background: rgba(255, 255, 255, 0.32);
    transform: rotate(90deg);
}

.users-modal-panel form {
    display: flex;
    flex-direction: column;
    flex: 1;
    min-height: 0;
}

.form-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 22px 20px;
    padding: 28px;
    overflow-y: auto;
    flex: 1;
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: 8px;
    min-width: 0;
}

.form-group.full-width {
    grid-column: 1 / -1;
}

.form-group label {
    color: #34495e;
    font-size: 13px;
    font-weight: 650;
}

.form-group label span {
    color: #d9534f;
}

.form-group input,
.form-group select {
    width: 100%;
    min-height: 46px;
    padding: 12px 15px;
    border: 1.5px solid #dfe5ec;
    border-radius: 10px;
    outline: none;
    color: #334155;
    font-family: inherit;
    font-size: 14px;
    background-color: #f9fafc;
    transition: 0.2s ease;
}

.form-group select {
    appearance: none;
    -webkit-appearance: none;
    padding-right: 40px;
    cursor: pointer;
    background-image: url("data:image/svg+xml;charset=UTF-8,%3Csvg xmlns='http://www.w3.org/2000/svg' width='14' height='14' viewBox='0 0 24 24' fill='none' stroke='%2364748b' stroke-width='2.5' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='6 9 12 15 18 9'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 14px center;
}

.form-group input:hover,
.form-group select:hover {
    border-color: #b9c6d8;
}

.form-group input:focus,
.form-group select:focus {
    border-color: #3B5998;
    background-color: #ffffff;
    box-shadow: 0 0 0 4px rgba(59, 89, 152, 0.12);
}

.form-group input::placeholder {
    color: #aab3bf;
    font-size: 13px;
}

.form-group small {
    font-size: 12px;
    color: #8994a2;
}

.form-error {
    margin: 0 28px 18px;
    padding: 13px 15px;
    border-radius: 10px;
    border-left: 4px solid #d9534f;
    background: #fdeaea;
    color: #b42323;
    font-size: 13px;
    line-height: 1.5;
}

.users-modal-footer {
    display: flex;
    justify-content: flex-end;
    align-items: center;
    gap: 12px;
    padding: 18px 28px;
    background: #f8fafc;
    border-top: 1px solid #e8edf4;
    flex-shrink: 0;
}

.btn-cancel {
    padding: 12px 22px;
    background: #ffffff;
    border: 1.5px solid #dfe5ec;
    color: #475569;
    border-radius: 10px;
    font-size: 13px;
    font-weight: 650;
    cursor: pointer;
    transition: 0.2s;
}

.btn-cancel:hover {
    background: #eef1f6;
}

/* =====================================
   FENÊTRE DES DÉTAILS
===================================== */

.users-details-modal {
    max-width: 560px;
}

.details-content {
    padding: 32px 30px 30px;
    text-align: center;
    background: #ffffff;
    overflow-y: auto;
    flex: 1;
    min-height: 0;
}

.details-avatar {
    width: 112px;
    height: 112px;
    margin: 0 auto 16px;
    border-radius: 50%;
    overflow: hidden;
    background: linear-gradient(135deg, #eaf0fc, #e8f5e9);
    color: #3B5998;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 34px;
    font-weight: 700;
    border: 4px solid #ffffff;
    box-shadow: 0 0 0 3px #dbe5f6, 0 8px 22px rgba(59, 89, 152, 0.22);
}

.details-content h3 {
    margin: 0 0 10px;
    color: #173b63;
    font-size: 22px;
    font-weight: 750;
}

.details-role {
    display: inline-block;
    margin: 0 0 26px;
    padding: 7px 17px;
    border-radius: 20px;
    background: #e8f5e9;
    color: #2E7D32;
    font-size: 12.5px;
    font-weight: 700;
}

.details-list {
    text-align: left;
    border: 1px solid #e9edf3;
    border-radius: 14px;
    overflow: hidden;
    background: #ffffff;
}

.details-list div {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
    padding: 15px 18px;
    border-bottom: 1px solid #edf0f4;
    font-size: 13.5px;
    transition: background 0.2s;
}

.details-list div:nth-child(odd) {
    background: #fafbfd;
}

.details-list div:hover {
    background: #f1f6fd;
}

.details-list div:last-child {
    border-bottom: none;
}

.details-list span {
    color: #8491a2;
    font-weight: 500;
    flex-shrink: 0;
}

.details-list strong {
    color: #263f5b;
    font-weight: 650;
    text-align: right;
    overflow-wrap: anywhere;
}

.details-close {
    margin-top: 24px;
    width: 100%;
    min-height: 46px;
    border-radius: 10px;
}

/* =====================================
   RESPONSIVE
===================================== */

@media (max-width: 1100px) {
    .stats-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

/* Sur petit écran, le tableau défile au lieu d'écraser le texte */

@media (max-width: 1000px) {
    table {
        min-width: 760px;
    }
}

@media (max-width: 700px) {
    .users-page {
        padding: 15px;
    }

    .page-header {
        align-items: flex-start;
        flex-direction: column;
    }

    .page-header h1 {
        font-size: 22px;
    }

    .btn-primary {
        width: 100%;
    }

    .stats-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 10px;
    }

    .stat-card {
        padding: 13px;
        gap: 9px;
    }

    .stat-icon {
        width: 38px;
        height: 38px;
        min-width: 38px;
        font-size: 15px;
    }

    .stat-card h2 {
        font-size: 21px;
    }

    .stat-card p {
        font-size: 10px;
    }

    .filter-selects {
        flex-direction: column;
    }

    .filter-selects select,
    .btn-reset {
        width: 100%;
    }

    .search-box button {
        padding: 0 12px;
        font-size: 11px;
    }

    .table-header {
        padding: 15px;
    }

    .users-modal-overlay {
        padding: 12px;
    }

    .users-modal-panel {
        max-width: 100%;
        border-radius: 14px;
    }

    .users-modal-header {
        padding: 18px 20px;
    }

    .users-modal-header h2 {
        font-size: 18px;
    }

    .form-grid {
        grid-template-columns: 1fr;
        padding: 20px;
        gap: 16px;
    }

    .form-group.full-width {
        grid-column: auto;
    }

    .form-error {
        margin: 0 20px 15px;
    }

    .users-modal-footer {
        flex-direction: column-reverse;
        padding: 16px 20px;
    }

    .users-modal-footer button {
        width: 100%;
    }

    .details-content {
        padding: 24px 18px;
    }

    .details-avatar {
        width: 92px;
        height: 92px;
        font-size: 28px;
    }

    .details-content h3 {
        font-size: 19px;
    }

    .details-list div {
        padding: 13px;
        gap: 12px;
        font-size: 12.5px;
    }

    .pagination {
        flex-direction: column;
    }
}

@media (max-width: 380px) {
    .stats-grid {
        grid-template-columns: 1fr;
    }

    .details-list div {
        flex-direction: column;
        align-items: flex-start;
        gap: 5px;
    }

    .details-list strong {
        text-align: left;
    }
}
</style>
