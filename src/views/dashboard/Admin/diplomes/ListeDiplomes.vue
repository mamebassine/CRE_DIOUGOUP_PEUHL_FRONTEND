<template>
    <div>
        <div class="diplomes-container">

            <div class="page-header">
                <div>
                    <h1>Gestion des diplômes et attestations</h1>
                    <p>Consultez et gérez les demandes des apprenants.</p>
                </div>

                <button type="button" @click="chargerDemandes" :disabled="chargement">
                    {{ chargement ? "Chargement..." : "Actualiser" }}
                </button>
            </div>

            <div class="stats-container">
                <div class="stat-card">
                    <span>Total des demandes</span>
                    <h2>{{ demandes.length }}</h2>
                </div>

                <div class="stat-card attente">
                    <span>En attente</span>
                    <h2>{{ compterStatut("en_attente") }}</h2>
                </div>

                <div class="stat-card valide">
                    <span>Validées</span>
                    <h2>{{ compterStatut("valide") }}</h2>
                </div>

                <div class="stat-card refuse">
                    <span>Refusées</span>
                    <h2>{{ compterStatut("refuse") }}</h2>
                </div>
            </div>

            <p v-if="erreur" class="message-erreur">{{ erreur }}</p>
            <p v-if="message" class="message-succes">{{ message }}</p>

            <div class="table-container">
                <h2>Liste des demandes</h2>

                <div v-if="chargement" class="message">
                    Chargement des demandes...
                </div>

                <div v-else-if="demandes.length === 0" class="message">
                    Aucune demande de diplôme ou d'attestation pour le moment.
                </div>

                <table v-else>
                    <thead>
                        <tr>
                            <th>N°</th>
                            <th>Apprenant</th>
                            <th>Document</th>
                            <th>Formation</th>
                            <th>Date de demande</th>
                            <th>Statut</th>
                            <th>Actions</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr v-for="(demande, index) in demandes" :key="demande.id">
                            <td>{{ index + 1 }}</td>
                            <td>{{ demande.prenom }} {{ demande.nom }}</td>
                            <td>{{ demande.type_document }}</td>
                            <td>{{ demande.formation }}</td>
                            <td>{{ formaterDate(demande.date_demande) }}</td>

                            <td>
                                <span :class="['badge-statut', demande.statut]">
                                    {{ libelleStatut(demande.statut) }}
                                </span>
                            </td>

                            <td>
                                <div class="actions">
                                    <button
                                        type="button"
                                        class="btn-voir"
                                        @click.stop="voirDetails(demande)"
                                    >
                                        Voir
                                    </button>

                                    <button
                                        v-if="demande.fichier_demande"
                                        type="button"
                                        class="btn-telecharger"
                                        @click.stop="telechargerDemande(demande)"
                                    >
                                        Lettre PDF
                                    </button>

                                    <button
                                        v-if="demande.fichier_pdf"
                                        type="button"
                                        class="btn-telecharger"
                                        @click.stop="telechargerDocument(demande)"
                                    >
                                        Document PDF
                                    </button>

                                    <template v-if="demande.statut === 'en_attente'">
                                        <button
                                            type="button"
                                            class="btn-valider"
                                            @click.stop="ouvrirTraitement(demande, 'valide')"
                                        >
                                            Valider
                                        </button>

                                        <button
                                            type="button"
                                            class="btn-refuser"
                                            @click.stop="ouvrirTraitement(demande, 'refuse')"
                                        >
                                            Refuser
                                        </button>
                                    </template>
                                </div>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

        <Teleport to="body">

            <!-- ================= DÉTAILS ================= -->
            <div
                v-if="demandeSelectionnee && mode === 'details'"
                class="dip-overlay"
                @click.self="fermerModal"
            >
                <div class="dip-modal">

                    <div class="dip-header">
                        <div class="dip-header-left">
                            <div class="dip-avatar">
                                {{ (demandeSelectionnee.prenom || "?").charAt(0) }}{{ (demandeSelectionnee.nom || "").charAt(0) }}
                            </div>

                            <div>
                                <h2>Détails de la demande</h2>
                                <p>
                                    {{ demandeSelectionnee.prenom }} {{ demandeSelectionnee.nom }}
                                    · {{ demandeSelectionnee.type_document }}
                                </p>
                            </div>
                        </div>

                        <button type="button" class="btn-fermer" @click="fermerModal">×</button>
                    </div>

                    <div class="dip-body">

                        <div class="detail-section">
                            <h3 class="detail-title">Informations de l'apprenant</h3>

                            <div class="detail-grid">
                                <div class="detail-item">
                                    <span>Prénom</span>
                                    <strong>{{ demandeSelectionnee.prenom }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Nom</span>
                                    <strong>{{ demandeSelectionnee.nom }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Date de naissance</span>
                                    <strong>{{ formaterDate(demandeSelectionnee.date_naissance) }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Lieu de naissance</span>
                                    <strong>{{ demandeSelectionnee.lieu_naissance }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Téléphone</span>
                                    <strong>{{ demandeSelectionnee.telephone }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Fonction</span>
                                    <strong>{{ demandeSelectionnee.fonction || "Non renseignée" }}</strong>
                                </div>

                                <div class="detail-item full">
                                    <span>Adresse</span>
                                    <strong>{{ demandeSelectionnee.adresse }}</strong>
                                </div>
                            </div>
                        </div>

                        <div class="detail-section">
                            <h3 class="detail-title">Formation suivie</h3>

                            <div class="detail-grid">
                                <div class="detail-item full">
                                    <span>Formation</span>
                                    <strong>{{ demandeSelectionnee.formation }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Durée</span>
                                    <strong>{{ demandeSelectionnee.duree_formation || "Non renseignée" }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Période</span>
                                    <strong>{{ demandeSelectionnee.periode_formation || "Non renseignée" }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Année académique</span>
                                    <strong>{{ demandeSelectionnee.annee_academique || "Non renseignée" }}</strong>
                                </div>
                            </div>
                        </div>

                        <div class="detail-section">
                            <h3 class="detail-title">Suivi de la demande</h3>

                            <div class="detail-grid">
                                <div class="detail-item">
                                    <span>Document demandé</span>
                                    <strong>{{ demandeSelectionnee.type_document }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Statut</span>
                                    <strong>
                                        <span :class="['badge-statut', demandeSelectionnee.statut]">
                                            {{ libelleStatut(demandeSelectionnee.statut) }}
                                        </span>
                                    </strong>
                                </div>

                                <div class="detail-item">
                                    <span>Date de la demande</span>
                                    <strong>{{ formaterDate(demandeSelectionnee.date_demande) }}</strong>
                                </div>

                                <div class="detail-item">
                                    <span>Lieu de la demande</span>
                                    <strong>{{ demandeSelectionnee.lieu_demande || "Non renseigné" }}</strong>
                                </div>

                                <div v-if="demandeSelectionnee.numero_document" class="detail-item">
                                    <span>N° du document</span>
                                    <strong>{{ demandeSelectionnee.numero_document }}</strong>
                                </div>

                                <div v-if="demandeSelectionnee.date_delivrance" class="detail-item">
                                    <span>Date de délivrance</span>
                                    <strong>{{ formaterDate(demandeSelectionnee.date_delivrance) }}</strong>
                                </div>

                                <div v-if="demandeSelectionnee.motif_refus" class="detail-item full detail-refus">
                                    <span>Motif du refus</span>
                                    <strong>{{ demandeSelectionnee.motif_refus }}</strong>
                                </div>
                            </div>
                        </div>

                    </div>

                    <div class="dip-footer">
                        <button type="button" class="btn-annuler" @click="fermerModal">
                            Fermer
                        </button>
                    </div>

                </div>
            </div>

            <!-- ================= VALIDATION / REFUS ================= -->
            <div
                v-if="demandeSelectionnee && mode === 'traitement'"
                class="dip-overlay"
                @click.self="fermerModal"
            >
                <div class="dip-modal">

                    <div :class="['dip-header', statutTraitement === 'valide' ? 'entete-valide' : 'entete-refus']">
                        <div class="dip-header-left">
                            <div class="dip-avatar">
                                {{ statutTraitement === "valide" ? "✓" : "✕" }}
                            </div>

                            <div>
                                <h2>
                                    {{ statutTraitement === "valide" ? "Valider la demande" : "Refuser la demande" }}
                                </h2>
                                <p>
                                    {{ statutTraitement === "valide"
                                        ? "Confirmez la délivrance du document"
                                        : "Indiquez la raison du refus" }}
                                </p>
                            </div>
                        </div>

                        <button type="button" class="btn-fermer" @click="fermerModal">×</button>
                    </div>

                    <div class="dip-body formulaire">

                        <div class="recap">
                            <div class="recap-avatar">
                                {{ (demandeSelectionnee.prenom || "?").charAt(0) }}{{ (demandeSelectionnee.nom || "").charAt(0) }}
                            </div>

                            <div class="recap-texte">
                                <strong>{{ demandeSelectionnee.prenom }} {{ demandeSelectionnee.nom }}</strong>
                                <span>
                                    {{ demandeSelectionnee.type_document }} · {{ demandeSelectionnee.formation }}
                                </span>
                            </div>
                        </div>

                        <template v-if="statutTraitement === 'valide'">
                            <div class="champ">
                                <label>Numéro du diplôme ou de l'attestation</label>
                                <input v-model="form.numero_document" type="text">
                            </div>

                            <div class="champ">
                                <label>Date de délivrance</label>
                                <input v-model="form.date_delivrance" type="date">
                            </div>

                            <p class="note">
                                Ces champs sont préremplis. Il suffit de cliquer sur Confirmer :
                                le document PDF officiel sera généré automatiquement.
                            </p>
                        </template>

                        <template v-else>
                            <div class="champ">
                                <label>Motif du refus *</label>
                                <textarea
                                    v-model="form.motif_refus"
                                    rows="4"
                                    placeholder="Indiquez le motif du refus..."
                                ></textarea>
                            </div>
                        </template>

                        <p v-if="erreurTraitement" class="message-erreur">
                            {{ erreurTraitement }}
                        </p>

                    </div>

                    <div class="dip-footer">
                        <button type="button" class="btn-annuler" @click="fermerModal">
                            Annuler
                        </button>

                        <button
                            type="button"
                            :class="statutTraitement === 'valide' ? 'btn-valider' : 'btn-refuser'"
                            @click="traiterDemande"
                            :disabled="traitement"
                        >
                            {{ traitement ? "Enregistrement..." : "Confirmer" }}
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

const demandes = ref([]);
const chargement = ref(false);
const erreur = ref("");
const message = ref("");

const demandeSelectionnee = ref(null);
const mode = ref("");
const statutTraitement = ref("");
const traitement = ref(false);
const erreurTraitement = ref("");

const form = reactive({
    numero_document: "",
    date_delivrance: "",
    motif_refus: "",
    fichier_pdf: null
});

const chargerDemandes = async () => {
    chargement.value = true;
    erreur.value = "";

    try {
        const reponse = await api.get("/auth/diplomes");
        demandes.value = reponse.data.data || [];
    } catch (error) {
        console.error("Erreur de récupération :", error);
        erreur.value =
            error.response?.data?.message ||
            "Impossible de récupérer les demandes.";
    } finally {
        chargement.value = false;
    }
};

const compterStatut = (statut) => {
    return demandes.value.filter(d => d.statut === statut).length;
};

const libelleStatut = (statut) => {
    const statuts = {
        en_attente: "En attente",
        valide: "Validée",
        refuse: "Refusée",
        retire: "Retirée"
    };

    return statuts[statut] || statut;
};

// Affiche une date AAAA-MM-JJ sous la forme JJ/MM/AAAA (sans décalage)
const formaterDate = (date) => {
    if (!date) return "Non renseignée";

    const [annee, mois, jour] = String(date).slice(0, 10).split("-");

    return `${jour}/${mois}/${annee}`;
};

// Date du jour au format AAAA-MM-JJ
const dateDuJour = () => {
    const maintenant = new Date();
    const mois = String(maintenant.getMonth() + 1).padStart(2, "0");
    const jour = String(maintenant.getDate()).padStart(2, "0");

    return `${maintenant.getFullYear()}-${mois}-${jour}`;
};

// Numéro proposé automatiquement. Exemple : CRE-DIP-2026-0010
const genererNumeroSuggere = (demande) => {
    const prefixe = demande.type_document === "Diplome" ? "DIP" : "ATT";
    const annee = new Date().getFullYear();
    const numero = String(demande.id).padStart(4, "0");

    return `CRE-${prefixe}-${annee}-${numero}`;
};

const voirDetails = (demande) => {
    demandeSelectionnee.value = demande;
    mode.value = "details";
};

const ouvrirTraitement = (demande, statut) => {
    demandeSelectionnee.value = demande;
    statutTraitement.value = statut;
    mode.value = "traitement";
    erreurTraitement.value = "";

    const validation = statut === "valide";

    // Formulaire prérempli pour une validation
    form.numero_document = validation
        ? (demande.numero_document || genererNumeroSuggere(demande))
        : "";

    form.date_delivrance = validation ? dateDuJour() : "";
    form.motif_refus = "";
    form.fichier_pdf = null;
};



const traiterDemande = async () => {
    erreurTraitement.value = "";

    if (
        statutTraitement.value === "refuse" &&
        !form.motif_refus.trim()
    ) {
        erreurTraitement.value = "Veuillez renseigner le motif du refus.";
        return;
    }

    traitement.value = true;

    try {
        const donnees = new FormData();
        donnees.append("statut", statutTraitement.value);

        if (statutTraitement.value === "valide") {
            // Si un champ est vide, le serveur le génère automatiquement
            if (form.numero_document.trim()) {
                donnees.append("numero_document", form.numero_document.trim());
            }

            if (form.date_delivrance) {
                donnees.append("date_delivrance", form.date_delivrance);
            }

            if (form.fichier_pdf) {
                donnees.append("fichier_pdf", form.fichier_pdf);
            }
        } else {
            donnees.append("motif_refus", form.motif_refus);
        }

        donnees.append("_method", "PUT");

        await api.post(
            `/auth/diplomes/${demandeSelectionnee.value.id}`,
            donnees
        );

        const etaitValide = statutTraitement.value === "valide";

        message.value = etaitValide
            ? "La demande a été validée avec succès."
            : "La demande a été refusée avec succès.";

        fermerModal();
        await chargerDemandes();

    } catch (error) {
        console.error("Erreur de traitement :", error);

        const erreursValidation = error.response?.data?.errors;

        if (erreursValidation) {
            erreurTraitement.value = Object.values(erreursValidation)
                .flat()
                .join(" ");
        } else {
            erreurTraitement.value =
                error.response?.data?.message ||
                "Une erreur est survenue pendant le traitement.";
        }
    } finally {
        traitement.value = false;
    }
};

const ouvrirFichier = (chemin) => {
    if (!chemin) return;

    const url = `http://127.0.0.1:8000/storage/${chemin.replace(/^\/+/, "")}`;
    window.open(url, "_blank");
};

const telechargerDemande = (demande) => {
    if (!demande.fichier_demande) {
        erreur.value = "Aucun PDF de demande disponible.";
        return;
    }

    ouvrirFichier(demande.fichier_demande);
};

const telechargerDocument = (demande) => {
    if (!demande.fichier_pdf) {
        erreur.value = "Aucun document officiel disponible.";
        return;
    }

    ouvrirFichier(demande.fichier_pdf);
};

const fermerModal = () => {
    demandeSelectionnee.value = null;
    mode.value = "";
    statutTraitement.value = "";
    erreurTraitement.value = "";
};

onMounted(() => {
    chargerDemandes();
});
</script>

<style scoped>
/* =====================================
   CONTENEUR PRINCIPAL
===================================== */

*,
*::before,
*::after {
    box-sizing: border-box;
}

.diplomes-container {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    padding: 25px;
    margin: 0;
    overflow-x: hidden;
}

/* =====================================
   EN-TÊTE
===================================== */

.page-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    margin-bottom: 25px;
    min-width: 0;
}

.page-header h1 {
    color: #3B5998;
    margin-bottom: 8px;
    overflow-wrap: anywhere;
}

.page-header p {
    color: #777;
}

button {
    border: none;
    padding: 10px 14px;
    border-radius: 6px;
    cursor: pointer;
    font-size: 13px;
    max-width: 100%;
}

button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

.page-header button {
    background: #3B5998;
    color: white;
    padding: 11px 18px;
    flex-shrink: 0;
}

/* =====================================
   STATISTIQUES
===================================== */

.stats-container {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 15px;
    margin-bottom: 25px;
    width: 100%;
    min-width: 0;
}

.stat-card {
    min-width: 0;
    background: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 2px 8px #0000000d;
}

.stat-card span {
    color: #777;
    overflow-wrap: anywhere;
}

.stat-card h2 {
    margin-top: 10px;
    color: #3B5998;
}

.stat-card.attente h2 {
    color: #e69b19;
}

.stat-card.valide h2 {
    color: #2E7D32;
}

.stat-card.refuse h2 {
    color: #d32f2f;
}

/* =====================================
   MESSAGES
===================================== */

.message {
    text-align: center;
    padding: 30px;
    color: #777;
}

.message-erreur {
    color: #d32f2f;
    margin: 12px 0;
    overflow-wrap: anywhere;
}

.message-succes {
    color: #2E7D32;
    margin: 12px 0;
    overflow-wrap: anywhere;
}

/* =====================================
   TABLEAU
===================================== */

.table-container {
    width: 100%;
    max-width: 100%;
    min-width: 0;
    background: white;
    padding: 20px;
    border-radius: 10px;
    overflow-x: auto;
    overflow-y: visible;
    -webkit-overflow-scrolling: touch;
}

.table-container h2 {
    margin: 0 0 18px;
    font-size: 20px;
    font-weight: 700;
    color: #333;
}

.table-container table {
    width: 100%;
    min-width: 0;
    table-layout: auto;
    border-collapse: collapse;
}

.table-container th,
.table-container td {
    padding: 12px 8px;
    text-align: left;
    border-bottom: 1px solid #eee;
    vertical-align: middle;
    font-size: 13px;
    line-height: 1.5;
    white-space: nowrap;
    overflow-wrap: normal;
    word-break: normal;
}

.table-container th {
    background: #f5f7fb;
    color: #3B5998;
    font-size: 12.5px;
    font-weight: 700;
}

.table-container td {
    color: #444;
}

/* N° : colonne étroite */

.table-container th:nth-child(1),
.table-container td:nth-child(1) {
    width: 36px;
    padding-left: 12px;
    padding-right: 4px;
}

/* Formation : peut passer à la ligne entre les mots */

.table-container td:nth-child(4) {
    white-space: normal;
    min-width: 110px;
}

/* Actions : 2 boutons par ligne, jamais coupés */

.table-container th:last-child,
.table-container td:last-child {
    width: 210px;
    padding-right: 12px;
}

.table-container td:last-child {
    overflow: visible;
}

.table-container tbody tr {
    transition: background 0.2s;
}

.table-container tbody tr:hover {
    background: #f9fbfe;
}

.table-container tbody tr:last-child td {
    border-bottom: none;
}

/* =====================================
   BADGES DE STATUT
===================================== */

.badge-statut {
    display: inline-block;
    padding: 6px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 600;
    white-space: nowrap;
}

.badge-statut.en_attente {
    background: #fff3cd;
    color: #856404;
}

.badge-statut.valide {
    background: #d4edda;
    color: #155724;
}

.badge-statut.refuse {
    background: #f8d7da;
    color: #721c24;
}

.badge-statut.retire {
    background: #dbeafe;
    color: #1e40af;
}

/* =====================================
   ACTIONS
===================================== */

.actions {
    display: grid;
    grid-template-columns: repeat(2, 98px);
    gap: 6px;
}

.actions button {
    width: 100%;
    min-width: 0;
    padding: 8px 4px;
    font-size: 11.5px;
    font-weight: 600;
    white-space: nowrap;
    text-align: center;
    line-height: 1.3;
    transition: 0.25s ease;
}

.actions button:hover {
    transform: translateY(-1px);
    box-shadow: 0 3px 8px rgba(0, 0, 0, 0.1);
}

.btn-voir {
    background: #e8eef8;
    color: #3B5998;
}

.btn-telecharger {
    background: #e0f2fe;
    color: #0369a1;
}

.btn-valider {
    background: #2E7D32;
    color: white;
}

.btn-refuser {
    background: #d32f2f;
    color: white;
}

/* =====================================
   MODALE
===================================== */

.dip-overlay {
    position: fixed !important;
    inset: 0 !important;

    width: 100% !important;
    height: 100vh !important;
    height: 100dvh !important;

    background: rgba(15, 23, 42, 0.6);
    backdrop-filter: blur(3px);

    display: flex !important;
    align-items: center;
    justify-content: center;

    padding: 20px;
    overflow-x: hidden;
    overflow-y: auto;

    z-index: 2147483647 !important;
    visibility: visible !important;
    opacity: 1 !important;
}

.dip-modal {
    display: flex !important;
    flex-direction: column;
    visibility: visible !important;
    opacity: 1 !important;

    position: relative;
    flex-shrink: 0;

    width: 100%;
    max-width: 680px;
    min-width: 0;
    max-height: calc(100dvh - 40px);

    padding: 0;
    overflow: hidden;

    background: #ffffff;
    border-radius: 16px;
    box-shadow: 0 25px 60px rgba(15, 23, 42, 0.35);

    animation: modalIn 0.25s ease;
}

@keyframes modalIn {
    from {
        opacity: 0;
        transform: translateY(14px) scale(0.98);
    }

    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

/* En-tête */

.dip-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 14px;

    margin: 0;
    padding: 20px 26px;

    background: linear-gradient(135deg, #3B5998, #2d4579);
    color: #ffffff;
}

.dip-header.entete-valide {
    background: linear-gradient(135deg, #2E7D32, #1f5c23);
}

.dip-header.entete-refus {
    background: linear-gradient(135deg, #d32f2f, #a82424);
}

.dip-header-left {
    display: flex;
    align-items: center;
    gap: 14px;
    min-width: 0;
}

.dip-avatar {
    flex-shrink: 0;
    width: 46px;
    height: 46px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;

    background: rgba(255, 255, 255, 0.18);
    border: 1px solid rgba(255, 255, 255, 0.35);

    font-size: 16px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.dip-header h2 {
    margin: 0;
    color: #ffffff;
    font-size: 18px;
    font-weight: 700;
    overflow-wrap: anywhere;
}

.dip-header p {
    margin: 3px 0 0;
    color: rgba(255, 255, 255, 0.82);
    font-size: 12.5px;
    overflow-wrap: anywhere;
}

.btn-fermer {
    flex-shrink: 0;
    width: 34px;
    height: 34px;
    padding: 0;
    border-radius: 50%;

    display: flex;
    align-items: center;
    justify-content: center;

    background: rgba(255, 255, 255, 0.16);
    color: #ffffff;
    font-size: 22px;
    line-height: 1;
    transition: 0.2s ease;
}

.btn-fermer:hover {
    background: rgba(255, 255, 255, 0.3);
}

/* Corps (défile si le contenu est long) */

.dip-body {
    flex: 1;
    min-height: 0;
    padding: 22px 26px;
    overflow-y: auto;
    overflow-x: hidden;
}

/* =====================================
   DÉTAILS
===================================== */

.detail-section {
    margin-bottom: 22px;
}

.detail-section:last-child {
    margin-bottom: 0;
}

.detail-title {
    margin: 0 0 12px;
    padding-bottom: 8px;
    border-bottom: 2px solid #eef2f8;

    color: #3B5998;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.8px;
    text-transform: uppercase;
}

.detail-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 10px 14px;
    width: 100%;
    min-width: 0;
}

.detail-item {
    min-width: 0;
    padding: 10px 13px;
    background: #f8fafc;
    border: 1px solid #edf1f7;
    border-radius: 10px;
}

.detail-item.full {
    grid-column: 1 / -1;
}

.detail-item span {
    display: block;
    margin-bottom: 3px;
    color: #8a94a6;
    font-size: 11px;
    font-weight: 600;
}

.detail-item strong {
    display: block;
    color: #1e293b;
    font-size: 13.5px;
    font-weight: 600;
    line-height: 1.4;
    overflow-wrap: anywhere;
}

.detail-item .badge-statut {
    display: inline-block;
    margin: 0;
    color: inherit;
    font-size: 12px;
}

.detail-item .badge-statut.en_attente {
    color: #856404;
}

.detail-item .badge-statut.valide {
    color: #155724;
}

.detail-item .badge-statut.refuse {
    color: #721c24;
}

.detail-item .badge-statut.retire {
    color: #1e40af;
}

.detail-refus {
    background: #fff5f5;
    border-color: #f6caca;
}

.detail-refus strong {
    color: #b42323;
}

/* =====================================
   FORMULAIRE (VALIDER / REFUSER)
===================================== */

.formulaire {
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.recap {
    display: flex;
    align-items: center;
    gap: 13px;
    padding: 13px 15px;

    background: #f4f7fd;
    border: 1px solid #dfe7f5;
    border-radius: 12px;
}

.recap-avatar {
    flex-shrink: 0;
    width: 42px;
    height: 42px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;

    background: #3B5998;
    color: #ffffff;
    font-size: 14px;
    font-weight: 700;
    text-transform: uppercase;
}

.recap-texte {
    min-width: 0;
}

.recap-texte strong {
    display: block;
    color: #1e293b;
    font-size: 14.5px;
    font-weight: 700;
    overflow-wrap: anywhere;
}

.recap-texte span {
    display: block;
    margin-top: 2px;
    color: #64748b;
    font-size: 12.5px;
    overflow-wrap: anywhere;
}

.champ {
    display: flex;
    flex-direction: column;
    gap: 7px;
}

.champ label {
    color: #334155;
    font-size: 13px;
    font-weight: 600;
}

.champ input,
.champ textarea {
    display: block;
    width: 100%;
    max-width: 100%;
    padding: 11px 13px;

    background: #ffffff;
    color: #1e293b;
    border: 1px solid #d6dde8;
    border-radius: 9px;

    font-family: inherit;
    font-size: 14px;
    outline: none;
    transition: 0.2s ease;
}

.champ textarea {
    resize: vertical;
    min-height: 95px;
}

.champ input:focus,
.champ textarea:focus {
    border-color: #3B5998;
    box-shadow: 0 0 0 3px rgba(59, 89, 152, 0.14);
}

.note {
    margin: 0;
    padding: 11px 14px;

    background: #eef7ef;
    border-left: 4px solid #2E7D32;
    border-radius: 8px;

    color: #355c39;
    font-size: 12.5px;
    line-height: 1.6;
    overflow-wrap: anywhere;
}

.dip-body .message-erreur {
    margin: 0;
    padding: 11px 14px;

    background: #fdecec;
    border-left: 4px solid #d32f2f;
    border-radius: 8px;

    color: #b42323;
    font-size: 13px;
}

/* =====================================
   PIED DE MODALE
===================================== */

.dip-footer {
    display: flex;
    justify-content: flex-end;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;

    width: 100%;
    margin: 0;
    padding: 15px 26px;

    background: #f8fafc;
    border-top: 1px solid #e8edf4;
}

.dip-footer button {
    padding: 10px 24px;
    border-radius: 9px;
    font-size: 13px;
    font-weight: 600;
    transition: 0.2s ease;
}

.btn-annuler {
    background: #ffffff;
    color: #475569;
    border: 1px solid #d6dde8;
}

.btn-annuler:hover {
    background: #eef1f6;
}

.dip-footer .btn-valider:hover:not(:disabled) {
    background: #256629;
}

.dip-footer .btn-refuser:hover:not(:disabled) {
    background: #b32626;
}

@media (max-width: 560px) {
    .detail-grid {
        grid-template-columns: 1fr;
    }

    .dip-header {
        padding: 16px 18px;
    }

    .dip-body {
        padding: 18px;
    }

    .dip-footer {
        padding: 13px 18px;
    }
}

/* =====================================
   TABLETTES
===================================== */

@media (max-width: 1000px) {
    .stats-container {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .table-container table {
        min-width: 860px;
    }
}

@media (max-width: 768px) {
    .page-header {
        align-items: flex-start;
        flex-direction: column;
    }

    .diplomes-container {
        padding: 20px;
    }

    .table-container {
        padding: 15px;
    }
}

/* =====================================
   MOBILES
===================================== */

@media (max-width: 450px) {
    .diplomes-container {
        padding: 12px;
    }

    .stats-container {
        grid-template-columns: 1fr;
    }

    .stat-card {
        padding: 16px;
    }

    .table-container {
        padding: 12px;
    }

    .dip-overlay {
        align-items: flex-start;
        padding: 10px;
    }

    .dip-modal {
        max-height: calc(100dvh - 20px);
    }

    .dip-header h2 {
        font-size: 16px;
    }

    .dip-footer {
        flex-direction: column;
    }

    .dip-footer button {
        width: 100%;
    }
}
</style>
