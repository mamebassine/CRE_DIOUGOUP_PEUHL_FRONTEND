
<template>
    <div>
        <div class="page-container">

            <div class="page-header">
                <div>
                    <h1>Ma boîte à idées</h1>
                    <p>
                        Envoyez vos suggestions, questions, réclamations ou demandes
                        au CRE Diougoup Peuhl.
                    </p>
                </div>

                <button type="button" class="btn-nouveau" @click="ouvrirNouveau">
                    + Nouveau message
                </button>
            </div>

            <!-- Statistiques -->
            <div class="stats-grid">
                <div class="stat-card">
                    <span>Messages envoyés</span>
                    <strong>{{ idees.length }}</strong>
                </div>

                <div class="stat-card nouveau">
                    <span>En attente</span>
                    <strong>{{ compterStatut("Nouveau") }}</strong>
                </div>

                <div class="stat-card en-cours">
                    <span>En cours</span>
                    <strong>{{ compterStatut("En cours") }}</strong>
                </div>

                <div class="stat-card traite">
                    <span>Traités</span>
                    <strong>{{ compterStatut("Traite") }}</strong>
                </div>
            </div>

            <!-- Messages -->
            <p v-if="message" class="alerte succes">{{ message }}</p>
            <p v-if="erreur" class="alerte erreur">{{ erreur }}</p>

            <div class="content-card">

                <div class="section-header">
                    <h2>Mes messages</h2>

                    <button
                        type="button"
                        class="btn-actualiser"
                        @click="chargerIdees"
                        :disabled="chargement"
                    >
                        {{ chargement ? "Chargement..." : "Actualiser" }}
                    </button>
                </div>

                <div v-if="chargement" class="vide">
                    Chargement de vos messages...
                </div>

                <div v-else-if="idees.length === 0" class="vide">
                    <div class="vide-icone">💡</div>
                    <h3>Aucun message pour le moment</h3>
                    <p>Une idée, une question ou un problème ? Écrivez-nous.</p>

                    <button type="button" class="btn-nouveau" @click="ouvrirNouveau">
                        Envoyer mon premier message
                    </button>
                </div>

                <div v-else class="table-container">
                    <table>
                        <thead>
                            <tr>
                                <th>Type</th>
                                <th>Objet</th>
                                <th>Envoyé le</th>
                                <th>Statut</th>
                                <th>Réponse</th>
                                <th>Actions</th>
                            </tr>
                        </thead>

                        <tbody>
                            <tr v-for="idee in idees" :key="idee.id">
                                <td>
                                    <span class="badge-type">
                                        {{ libelleType(idee.type_message) }}
                                    </span>
                                </td>

                                <td class="colonne-objet">{{ idee.objet }}</td>

                                <td>{{ formaterDate(idee.created_at) }}</td>

                                <td>
                                    <span :class="['badge-statut', classeStatut(idee.statut)]">
                                        {{ libelleStatut(idee.statut) }}
                                    </span>
                                </td>

                                <td>
                                    <span v-if="idee.reponse" class="badge-reponse">
                                        Réponse reçue
                                    </span>
                                    <span v-else class="pas-de-reponse">—</span>
                                </td>

                                <td>
                                    <div class="actions">
                                        <button
                                            type="button"
                                            class="btn-voir"
                                            @click="voirIdee(idee)"
                                        >
                                            Voir
                                        </button>

                                        <button
                                            v-if="idee.statut !== 'Traite'"
                                            type="button"
                                            class="btn-modifier"
                                            @click="ouvrirModification(idee)"
                                        >
                                            Modifier
                                        </button>
                                    </div>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>

        <Teleport to="body">

            <!-- VOIR LE MESSAGE ET LA REPONSE -->
            <div
                v-if="mode === 'details' && ideeSelectionnee"
                class="dip-overlay"
                @click.self="fermerModal"
            >
                <div class="dip-modal">
                    <div class="dip-header">
                        <h2>Mon message</h2>
                        <button type="button" class="btn-fermer" @click="fermerModal">×</button>
                    </div>

                    <div class="infos-message">
                        <p><strong>Type :</strong> {{ libelleType(ideeSelectionnee.type_message) }}</p>
                        <p>
                            <strong>Statut :</strong>
                            {{ libelleStatut(ideeSelectionnee.statut) }}
                        </p>
                        <p><strong>Envoyé le :</strong> {{ formaterDate(ideeSelectionnee.created_at) }}</p>
                    </div>

                    <h3 class="objet-message">{{ ideeSelectionnee.objet }}</h3>

                    <div class="texte-message">{{ ideeSelectionnee.message }}</div>

                    <div v-if="ideeSelectionnee.reponse" class="bloc-reponse">
                        <h4>Réponse du centre</h4>
                        <div class="texte-reponse">{{ ideeSelectionnee.reponse }}</div>
                        <small v-if="ideeSelectionnee.date_reponse">
                            Répondu le {{ formaterDate(ideeSelectionnee.date_reponse) }}
                        </small>
                    </div>

                    <div v-else class="bloc-attente">
                        Le centre n'a pas encore répondu. Vous serez prévenu par
                        notification et par email.
                    </div>

                    <div class="dip-footer">
                        <button type="button" class="btn-annuler" @click="fermerModal">
                            Fermer
                        </button>
                    </div>
                </div>
            </div>

            <!-- NOUVEAU MESSAGE / MODIFICATION -->
            <div
                v-if="mode === 'formulaire'"
                class="dip-overlay"
                @click.self="fermerModal"
            >
                <div class="dip-modal">
                    <div class="dip-header">
                        <h2>{{ ideeSelectionnee ? "Modifier mon message" : "Nouveau message" }}</h2>
                        <button type="button" class="btn-fermer" @click="fermerModal">×</button>
                    </div>

                    <div class="formulaire">
                        <label>Type de message *</label>
                        <select v-model="formIdee.type_message">
                            <option value="">Choisir un type</option>
                            <option value="Suggestion">Suggestion</option>
                            <option value="Reclamation">Réclamation</option>
                            <option value="Question">Question</option>
                            <option value="Demande">Demande</option>
                        </select>

                        <label>Objet *</label>
                        <input
                            v-model.trim="formIdee.objet"
                            type="text"
                            maxlength="255"
                            placeholder="Résumez votre message en quelques mots"
                        >

                        <label>Message *</label>
                        <textarea
                            v-model="formIdee.message"
                            rows="6"
                            placeholder="Écrivez votre message ici..."
                        ></textarea>

                        <small v-if="ideeSelectionnee">
                            Votre message modifié sera relu par le centre.
                            Vous ne pouvez plus le modifier une fois qu'il est traité.
                        </small>

                        <p v-if="erreurModal" class="alerte erreur">{{ erreurModal }}</p>
                    </div>

                    <div class="dip-footer">
                        <button type="button" class="btn-annuler" @click="fermerModal">
                            Annuler
                        </button>

                        <button
                            type="button"
                            class="btn-envoyer"
                            @click="enregistrerIdee"
                            :disabled="enregistrement"
                        >
                            {{ enregistrement
                                ? "Envoi en cours..."
                                : (ideeSelectionnee ? "Enregistrer" : "Envoyer") }}
                        </button>
                    </div>
                </div>
            </div>

        </Teleport>
    </div>
</template>

<script setup>
import { ref, reactive, onMounted } from "vue";
import api from "@/api/api";

const idees = ref([]);
const chargement = ref(false);
const erreur = ref("");
const message = ref("");

// Fenêtres : "" | "details" | "formulaire"
const mode = ref("");
const ideeSelectionnee = ref(null);
const enregistrement = ref(false);
const erreurModal = ref("");

const formIdee = reactive({
    type_message: "",
    objet: "",
    message: ""
});

// Récupérer les messages de l'apprenant connecté
const chargerIdees = async () => {
    chargement.value = true;
    erreur.value = "";

    try {
        const reponse = await api.get("/auth/boite-idees");
        const donnees = reponse.data;

        idees.value = Array.isArray(donnees)
            ? donnees
            : (donnees.data || []);

    } catch (error) {
        console.error("Erreur chargement boîte à idées :", error);

        erreur.value =
            error.response?.data?.message ||
            "Impossible de récupérer vos messages.";
    } finally {
        chargement.value = false;
    }
};

const compterStatut = (statut) => {
    return idees.value.filter(idee => idee.statut === statut).length;
};

const libelleType = (type) => {
    return type === "Reclamation" ? "Réclamation" : type;
};

const libelleStatut = (statut) => {
    const statuts = {
        "Nouveau": "En attente",
        "En cours": "En cours",
        "Traite": "Traité"
    };

    return statuts[statut] || statut;
};

const classeStatut = (statut) => {
    const classes = {
        "Nouveau": "nouveau",
        "En cours": "en-cours",
        "Traite": "traite"
    };

    return classes[statut] || "";
};

const formaterDate = (date) => {
    if (!date) return "—";

    return new Date(date).toLocaleString("fr-FR", {
        day: "2-digit",
        month: "2-digit",
        year: "numeric",
        hour: "2-digit",
        minute: "2-digit"
    });
};

// Voir un message et sa réponse
const voirIdee = (idee) => {
    ideeSelectionnee.value = idee;
    mode.value = "details";
};

// Écrire un nouveau message
const ouvrirNouveau = () => {
    ideeSelectionnee.value = null;
    mode.value = "formulaire";
    erreurModal.value = "";

    formIdee.type_message = "";
    formIdee.objet = "";
    formIdee.message = "";
};

// Modifier un message (formulaire prérempli)
const ouvrirModification = (idee) => {
    ideeSelectionnee.value = idee;
    mode.value = "formulaire";
    erreurModal.value = "";

    formIdee.type_message = idee.type_message;
    formIdee.objet = idee.objet;
    formIdee.message = idee.message;
};

// Envoyer ou enregistrer
const enregistrerIdee = async () => {
    erreurModal.value = "";

    if (
        !formIdee.type_message ||
        !formIdee.objet.trim() ||
        !formIdee.message.trim()
    ) {
        erreurModal.value = "Veuillez remplir tous les champs obligatoires (*).";
        return;
    }

    enregistrement.value = true;

    try {
        let reponse;

        if (ideeSelectionnee.value) {
            reponse = await api.put(
                `/auth/boite-idees/${ideeSelectionnee.value.id}`,
                { ...formIdee }
            );
        } else {
            reponse = await api.post("/auth/boite-idees", { ...formIdee });
        }

        message.value = reponse.data.message || "Votre message a été enregistré.";

        fermerModal();
        await chargerIdees();

    } catch (error) {
        console.error("Erreur enregistrement message :", error);

        const erreursValidation = error.response?.data?.errors;

        if (erreursValidation) {
            erreurModal.value = Object.values(erreursValidation)
                .flat()
                .join(" ");
        } else {
            erreurModal.value =
                error.response?.data?.message ||
                "Impossible d'enregistrer votre message.";
        }
    } finally {
        enregistrement.value = false;
    }
};

const fermerModal = () => {
    mode.value = "";
    ideeSelectionnee.value = null;
    erreurModal.value = "";
};

onMounted(() => {
    chargerIdees();
});
</script>

<style scoped>
/* =========================================
   RÈGLES GÉNÉRALES
========================================= */

*,
*::before,
*::after {
    box-sizing: border-box;
}

/* =========================================
   CONTENEUR PRINCIPAL
========================================= */

.page-container {
    display: block;
    width: 100%;
    max-width: 100%;
    min-width: 0;
    margin: 0;
    padding: 25px;
    overflow-x: hidden;
    box-sizing: border-box;
}

/* =========================================
   EN-TÊTE
========================================= */

.page-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    width: 100%;
    min-width: 0;
    margin-bottom: 25px;
}

.page-header > div {
    flex: 1 1 250px;
    min-width: 0;
}

.page-header h1 {
    color: #3B5998;
    font-size: 25px;
    margin: 0 0 8px;
    overflow-wrap: anywhere;
}

.page-header p {
    color: #666;
    margin: 0;
    line-height: 1.5;
    overflow-wrap: anywhere;
}

button {
    border: none;
    border-radius: 7px;
    cursor: pointer;
    font-size: 13px;
    max-width: 100%;
    box-sizing: border-box;
}

button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

.btn-nouveau {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background: #2E7D32;
    color: white;
    padding: 12px 18px;
    border-radius: 8px;
    font-weight: 600;
    flex-shrink: 0;
    white-space: normal;
    overflow-wrap: anywhere;
}

.btn-nouveau:hover {
    background: #256529;
}

/* =========================================
   STATISTIQUES
========================================= */

.stats-grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 18px;
    width: 100%;
    min-width: 0;
    margin-bottom: 25px;
}

.stat-card {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    background: white;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.05);
    border-left: 4px solid #3B5998;
    display: flex;
    flex-direction: column;
    gap: 12px;
    overflow: hidden;
}

.stat-card span {
    color: #666;
    font-size: 14px;
    overflow-wrap: anywhere;
}

.stat-card strong {
    font-size: 27px;
    color: #3B5998;
}

.stat-card.nouveau {
    border-color: #ed9c28;
}

.stat-card.nouveau strong {
    color: #ed9c28;
}

.stat-card.en-cours {
    border-color: #1e88e5;
}

.stat-card.en-cours strong {
    color: #1e88e5;
}

.stat-card.traite {
    border-color: #2E7D32;
}

.stat-card.traite strong {
    color: #2E7D32;
}

/* =========================================
   ALERTES
========================================= */

.alerte {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    padding: 14px;
    border-radius: 8px;
    margin-bottom: 18px;
    overflow-wrap: anywhere;
}

.alerte.succes {
    background: #e8f5e9;
    color: #2E7D32;
}

.alerte.erreur {
    background: #ffebee;
    color: #c62828;
}

/* =========================================
   CARTE PRINCIPALE
========================================= */

.content-card {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    background: white;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.05);
    overflow: hidden;
}

/* =========================================
   EN-TÊTE DE SECTION
========================================= */

.section-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
    width: 100%;
    min-width: 0;
    margin-bottom: 22px;
}

.section-header h2 {
    color: #333;
    font-size: 19px;
    min-width: 0;
    margin: 0;
    overflow-wrap: anywhere;
}

.btn-actualiser {
    background: #f0f3f8;
    color: #3B5998;
    padding: 9px 14px;
    flex-shrink: 0;
}

/* =========================================
   ÉTAT VIDE
========================================= */

.vide {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    text-align: center;
    padding: 40px 15px;
    color: #777;
    overflow-wrap: anywhere;
}

.vide-icone {
    font-size: 45px;
    margin-bottom: 12px;
}

.vide h3 {
    color: #333;
    margin-bottom: 8px;
}

.vide p {
    margin-bottom: 18px;
    overflow-wrap: anywhere;
}

/* =========================================
   TABLEAU (identique à la page Diplômes)
========================================= */

.table-container {
    display: block;
    width: 100%;
    max-width: 100%;
    min-width: 0;
    overflow-x: hidden;
    overflow-y: visible;
    border: 1px solid #e8edf3;
    border-radius: 12px;
    box-sizing: border-box;
}

.table-container table {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    table-layout: fixed;
    border-collapse: separate;
    border-spacing: 0;
    text-align: left;
}

.table-container thead {
    background: #173b63;
}

.table-container th {
    padding: 16px 14px;
    background: #173b63;
    color: #ffffff;
    font-size: 11.5px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    line-height: 1.3;
    text-align: left;
    overflow-wrap: anywhere;
}

.table-container td {
    padding: 16px 14px;
    color: #526477;
    font-size: 13px;
    line-height: 1.5;
    text-align: left;
    border-bottom: 1px solid #edf0f4;
    vertical-align: middle;
    overflow-wrap: anywhere;
    word-break: normal;
}

.table-container th:first-child,
.table-container td:first-child {
    padding-left: 22px;
}

.table-container th:last-child,
.table-container td:last-child {
    padding-right: 22px;
}

.table-container tbody tr {
    transition: background 0.2s;
}

.table-container tbody tr:hover {
    background: #f5f9fd;
}

.table-container tbody tr:last-child td {
    border-bottom: none;
}

/* Largeur des six colonnes */

.table-container th:nth-child(1),
.table-container td:nth-child(1) {
    width: 14%;
}

.table-container th:nth-child(2),
.table-container td:nth-child(2) {
    width: 19%;
}

.table-container th:nth-child(3),
.table-container td:nth-child(3) {
    width: 17%;
}

.table-container th:nth-child(4),
.table-container td:nth-child(4) {
    width: 13%;
}

.table-container th:nth-child(5),
.table-container td:nth-child(5) {
    width: 18%;
}

.table-container th:nth-child(6),
.table-container td:nth-child(6) {
    width: 19%;
}

/* Objet du message */

.colonne-objet {
    color: #263f5b;
    font-weight: 650;
    overflow-wrap: anywhere;
    word-break: normal;
}

/* =========================================
   BADGES
========================================= */

.badge-type {
    display: inline-block;
    max-width: 100%;
    background: #eef2f8;
    color: #3B5998;
    padding: 6px 14px;
    border-radius: 20px;
    font-size: 11.5px;
    font-weight: 700;
    letter-spacing: 0.02em;
    white-space: nowrap;
    text-align: center;
}

.badge-statut {
    display: inline-block;
    max-width: 100%;
    padding: 6px 14px;
    border-radius: 20px;
    font-size: 11.5px;
    font-weight: 700;
    letter-spacing: 0.02em;
    white-space: nowrap;
    text-align: center;
}

.badge-statut.nouveau {
    background: #fff3cd;
    color: #856404;
}

.badge-statut.en-cours {
    background: #dbeafe;
    color: #1e40af;
}

.badge-statut.traite {
    background: #e8f5e9;
    color: #2E7D32;
}

.badge-reponse {
    display: inline-block;
    max-width: 100%;
    background: #e8f5e9;
    color: #2E7D32;
    padding: 6px 14px;
    border-radius: 20px;
    font-size: 11.5px;
    font-weight: 700;
    letter-spacing: 0.02em;
    white-space: nowrap;
    text-align: center;
}

.pas-de-reponse {
    color: #aaa;
}

/* =========================================
   BOUTONS D'ACTION
========================================= */

.actions {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 6px;
    width: 100%;
    min-width: 0;
}

.actions button {
    width: 100%;
    min-width: 0;
    min-height: 32px;
    border: none;
    border-radius: 8px;
    padding: 7px 6px;
    font-size: 11px;
    font-weight: 650;
    cursor: pointer;
    transition: 0.25s ease;
    white-space: nowrap;
}

.actions button:not(:disabled):hover {
    transform: translateY(-1px);
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}

.btn-voir {
    background: #e8eef8;
    color: #3B5998;
}

.btn-voir:hover {
    background: #cfe2fa;
}

.btn-modifier {
    background: #fff3cd;
    color: #856404;
}

.btn-modifier:hover {
    background: #ffe4a8;
}

/* =========================================
   MODALES
========================================= */

.dip-overlay {
    position: fixed !important;
    inset: 0 !important;
    z-index: 2147483647 !important;
    display: flex !important;
    align-items: flex-start;
    justify-content: center;
    width: 100%;
    height: 100vh;
    height: 100dvh;
    padding: 20px;
    overflow-x: hidden;
    overflow-y: auto;
    box-sizing: border-box;
    background: rgba(0, 0, 0, 0.65);
    visibility: visible !important;
    opacity: 1 !important;
}

.dip-modal {
    display: block !important;
    visibility: visible !important;
    opacity: 1 !important;
    position: relative;
    width: 100%;
    max-width: 640px;
    min-width: 0;
    max-height: calc(100dvh - 40px);
    margin: auto;
    padding: 25px;
    overflow-x: hidden;
    overflow-y: auto;
    box-sizing: border-box;
    background: white;
    border-radius: 12px;
    box-shadow: 0 10px 40px #00000030;
}

/* En-tête de la modale */

.dip-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px;
    width: 100%;
    min-width: 0;
    margin-bottom: 18px;
}

.dip-header h2 {
    color: #3B5998;
    font-size: 20px;
    min-width: 0;
    max-width: 100%;
    margin: 0;
    overflow-wrap: anywhere;
}

.btn-fermer {
    flex-shrink: 0;
    background: #f1f1f1;
    font-size: 22px;
    padding: 3px 10px;
}

/* =========================================
   INFORMATIONS DU MESSAGE
========================================= */

.infos-message {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 8px 14px;
    width: 100%;
    min-width: 0;
    margin-bottom: 14px;
}

.infos-message p {
    min-width: 0;
    color: #555;
    font-size: 14px;
    overflow-wrap: anywhere;
}

.objet-message {
    color: #333;
    margin: 6px 0 10px;
    max-width: 100%;
    overflow-wrap: anywhere;
    word-break: normal;
}

.texte-message {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    background: #f7f8fa;
    border-left: 4px solid #3B5998;
    border-radius: 6px;
    padding: 14px;
    color: #444;
    line-height: 1.6;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    word-break: normal;
    margin-bottom: 16px;
}

/* =========================================
   RÉPONSE DU CENTRE
========================================= */

.bloc-reponse {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    background: #edf7ef;
    border-left: 4px solid #2E7D32;
    border-radius: 6px;
    padding: 14px;
    overflow-wrap: anywhere;
}

.bloc-reponse h4 {
    color: #2E7D32;
    margin-bottom: 8px;
}

.texte-reponse {
    color: #333;
    line-height: 1.6;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    word-break: normal;
    margin-bottom: 8px;
}

.bloc-reponse small {
    color: #667085;
}

.bloc-attente {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    background: #f0f5ff;
    color: #3B5998;
    padding: 14px;
    border-radius: 6px;
    line-height: 1.6;
    overflow-wrap: anywhere;
}

/* =========================================
   FORMULAIRE
========================================= */

.formulaire {
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 100%;
    max-width: 100%;
    min-width: 0;
}

.formulaire label {
    font-weight: 600;
    color: #333;
    font-size: 14px;
}

.formulaire input,
.formulaire select,
.formulaire textarea {
    display: block;
    width: 100%;
    max-width: 100%;
    min-width: 0;
    padding: 11px;
    border: 1px solid #ddd;
    border-radius: 6px;
    font-family: inherit;
    font-size: 14px;
    box-sizing: border-box;
}

.formulaire textarea {
    resize: vertical;
}

.formulaire small {
    color: #777;
    overflow-wrap: anywhere;
}

/* =========================================
   PIED DE MODALE
========================================= */

.dip-footer {
    display: flex;
    justify-content: flex-end;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
    width: 100%;
    min-width: 0;
    margin-top: 20px;
}

.dip-footer button {
    max-width: 100%;
    padding: 10px 16px;
    font-weight: 600;
    white-space: normal;
}

.btn-annuler {
    background: #eee;
    color: #333;
}

.btn-envoyer {
    background: #2E7D32;
    color: white;
}

/* =========================================
   RESPONSIVE - TABLETTES
========================================= */

@media screen and (max-width: 1000px) {

    .stats-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .page-container {
        padding: 20px;
    }
}

@media screen and (max-width: 900px) {

    .table-container {
        overflow-x: auto;
        overflow-y: hidden;
        -webkit-overflow-scrolling: touch;
    }

    .table-container table {
        min-width: 780px;
    }
}

/* =========================================
   RESPONSIVE - PETITS ÉCRANS
========================================= */

@media screen and (max-width: 800px) {

    .page-container {
        padding: 18px;
    }

    .content-card {
        padding: 18px;
    }

    .infos-message {
        grid-template-columns: minmax(0, 1fr);
    }

    .dip-modal {
        padding: 20px;
    }
}

/* =========================================
   RESPONSIVE - MOBILES
========================================= */

@media screen and (max-width: 600px) {

    .page-container {
        padding: 12px;
    }

    .page-header {
        align-items: flex-start;
    }

    .page-header > div {
        flex-basis: 100%;
    }

    .page-header h1 {
        font-size: 22px;
    }

    .stats-grid {
        grid-template-columns: minmax(0, 1fr);
        gap: 12px;
    }

    .content-card {
        padding: 14px;
    }

    .btn-nouveau {
        width: 100%;
    }

    .section-header {
        align-items: flex-start;
    }

    .table-container {
        overflow-x: auto;
        overflow-y: hidden;
    }

    .table-container table {
        min-width: 780px;
    }

    .dip-overlay {
        padding: 10px;
    }

    .dip-modal {
        max-height: calc(100dvh - 20px);
        padding: 16px;
    }

    .dip-footer {
        flex-direction: column;
        align-items: stretch;
    }

    .dip-footer button {
        width: 100%;
    }
}
</style>
