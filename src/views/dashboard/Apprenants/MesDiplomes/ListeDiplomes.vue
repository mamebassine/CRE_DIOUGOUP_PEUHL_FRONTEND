
<template>
    <div class="page-container">

        <!-- EN-TÊTE -->
        <div class="page-header">
            <div>
                <h1>Mes diplômes et attestations</h1>
                <p>
                    Consultez vos demandes de diplômes et d'attestations
                    auprès du CRE Diougoup Peuhl.
                </p>
            </div>

            <button
                v-if="infosChargees && peutFaireDemande"
                class="new-btn"
                @click="nouvelleDemande"
            >
                + Demander mon diplôme
            </button>

            <p v-else-if="infosChargees" class="info-demande">
                {{ messageBlocage }}
            </p>
        </div>

        <!-- STATISTIQUES -->
        <div class="stats-grid">
            <div class="stat-card">
                <span>Total des demandes</span>
                <strong>{{ demandes.length }}</strong>
            </div>

            <div class="stat-card pending">
                <span>En attente</span>
                <strong>{{ compterStatut('en_attente') }}</strong>
            </div>

            <div class="stat-card validated">
                <span>Validées</span>
                <strong>
                    {{ compterStatut('valide') + compterStatut('retire') }}
                </strong>
            </div>

            <div class="stat-card refused">
                <span>Refusées</span>
                <strong>{{ compterStatut('refuse') }}</strong>
            </div>
        </div>

        <!-- MESSAGES -->
        <div v-if="message" class="alert success">
            {{ message }}
        </div>

        <div v-if="erreur" class="alert error">
            {{ erreur }}
        </div>

        <div v-if="documentsPrets > 0" class="alert ready">
            {{
                documentsPrets === 1
                    ? "Votre demande a été validée : votre document est prêt à être téléchargé."
                    : `${documentsPrets} de vos demandes ont été validées : vos documents sont prêts à être téléchargés.`
            }}
        </div>

        <!-- CHARGEMENT -->
        <div v-if="chargement" class="loading">
            <span class="loader"></span>
            Chargement de vos demandes...
        </div>

        <!-- HISTORIQUE -->
        <div v-else class="content-card">

            <div class="section-header">
                <h2>Historique de mes demandes</h2>

                <button class="refresh-btn" @click="chargerDemandes">
                    ↻ Actualiser
                </button>
            </div>

            <!-- AUCUNE DEMANDE -->
            <div v-if="demandes.length === 0" class="empty-state">
                <div class="empty-icon">
                    {{ peutFaireDemande ? '🎓' : '⏳' }}
                </div>

                <h3>Aucune demande pour le moment</h3>

                <p v-if="infosChargees && peutFaireDemande">
                    Votre formation est terminée. Vous pouvez maintenant
                    demander votre diplôme ou votre attestation.
                </p>

                <p v-else-if="infosChargees">
                    {{ messageBlocage }}
                </p>

                <button
                    v-if="infosChargees && peutFaireDemande"
                    class="new-btn"
                    @click="nouvelleDemande"
                >
                    Demander mon diplôme
                </button>
            </div>

            <!-- TABLEAU -->
            <div v-else class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>N°</th>
                            <th>Document</th>
                            <th>Formation</th>
                            <th>Date de demande</th>
                            <th>Statut</th>
                            <th>Suite donnée</th>
                            <th>Actions</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr
                            v-for="(demande, index) in demandes"
                            :key="demande.id"
                        >
                            <td>{{ index + 1 }}</td>

                            <!-- NUMÉRO DU DOCUMENT MASQUÉ -->
                            <td>
                                <strong>{{ demande.type_document }}</strong>
                            </td>

                            <td>
                                {{ demande.formation || 'Non renseignée' }}
                            </td>

                            <td>
                                {{ formaterDate(demande.date_demande) }}
                            </td>

                            <td>
                                <span
                                    class="status"
                                    :class="demande.statut"
                                >
                                    {{ libelleStatut(demande.statut) }}
                                </span>
                            </td>

                            <td>
                                <template v-if="demande.statut === 'refuse'">
                                    <span class="motif">
                                        {{
                                            demande.motif_refus ||
                                            'Aucun motif indiqué'
                                        }}
                                    </span>
                                </template>

                                <template
                                    v-else-if="
                                        demande.statut === 'valide' ||
                                        demande.statut === 'retire'
                                    "
                                >
                                    <span class="info-delivrance">
                                        {{
                                            demande.date_delivrance
                                                ? 'Délivré le ' +
                                                  formaterDate(demande.date_delivrance)
                                                : 'Demande validée'
                                        }}
                                    </span>
                                </template>

                                <template v-else>
                                    <span class="info-attente">
                                        En cours de traitement
                                    </span>
                                </template>
                            </td>

                            <!-- TOUS LES BOUTONS RESTENT VISIBLES -->
                            <td>
                                <div class="actions">

                                    <button
                                        type="button"
                                        class="btn-voir"
                                        @click="voirDetails(demande)"
                                    >
                                        Voir
                                    </button>

                                    <button
                                        type="button"
                                        class="btn-modifier"
                                        :disabled="demande.statut !== 'en_attente'"
                                        :title="
                                            demande.statut !== 'en_attente'
                                                ? 'Modification disponible uniquement lorsque la demande est en attente'
                                                : 'Modifier la demande'
                                        "
                                        @click="ouvrirModification(demande)"
                                    >
                                        Modifier
                                    </button>

                                    <button
                                        type="button"
                                        class="btn-lettre"
                                        :disabled="!demande.fichier_demande"
                                        :title="
                                            !demande.fichier_demande
                                                ? 'Aucune lettre disponible'
                                                : 'Consulter ma lettre'
                                        "
                                        @click="ouvrirFichier(demande.fichier_demande)"
                                    >
                                        Ma lettre
                                    </button>

                                    <button
                                        type="button"
                                        class="btn-download"
                                        :disabled="!peutTelecharger(demande)"
                                        :title="
                                            !peutTelecharger(demande)
                                                ? 'Document disponible après validation'
                                                : 'Télécharger le document'
                                        "
                                        @click="telechargerDocument(demande)"
                                    >
                                        Télécharger
                                    </button>

                                </div>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

        <!-- FENÊTRES MODALES -->
        <Teleport to="body">

            <!-- DÉTAILS DE LA DEMANDE -->
            <div
                v-if="demandeSelectionnee && mode === 'details'"
                class="dip-overlay"
                @click.self="fermerModal"
            >
                <div class="dip-modal">

                    <div class="dip-header">
                        <h2>Détails de ma demande</h2>

                        <button
                            type="button"
                            class="btn-fermer"
                            @click="fermerModal"
                        >
                            ×
                        </button>
                    </div>

                    <div class="details-grid">
                        <p>
                            <strong>Document :</strong>
                            {{ demandeSelectionnee.type_document }}
                        </p>

                        <p>
                            <strong>Statut :</strong>
                            {{ libelleStatut(demandeSelectionnee.statut) }}
                        </p>

                        <p>
                            <strong>Prénom :</strong>
                            {{ demandeSelectionnee.prenom }}
                        </p>

                        <p>
                            <strong>Nom :</strong>
                            {{ demandeSelectionnee.nom }}
                        </p>

                        <p>
                            <strong>Date de naissance :</strong>
                            {{ formaterDate(demandeSelectionnee.date_naissance) }}
                        </p>

                        <p>
                            <strong>Lieu de naissance :</strong>
                            {{ demandeSelectionnee.lieu_naissance }}
                        </p>

                        <p>
                            <strong>Téléphone :</strong>
                            {{ demandeSelectionnee.telephone }}
                        </p>

                        <p>
                            <strong>Adresse :</strong>
                            {{ demandeSelectionnee.adresse }}
                        </p>

                        <p>
                            <strong>Fonction :</strong>
                            {{ demandeSelectionnee.fonction || "Non renseignée" }}
                        </p>

                        <p>
                            <strong>Formation :</strong>
                            {{ demandeSelectionnee.formation }}
                        </p>

                        <p>
                            <strong>Durée :</strong>
                            {{ demandeSelectionnee.duree_formation || "Non renseignée" }}
                        </p>

                        <p>
                            <strong>Période :</strong>
                            {{ demandeSelectionnee.periode_formation || "Non renseignée" }}
                        </p>



                        <p>
                            <strong>Année académique :</strong>
                            {{ demandeSelectionnee.annee_academique || "Non renseignée" }}
                        </p>

                        <p>
                            <strong>Lieu de la demande :</strong>
                            {{ demandeSelectionnee.lieu_demande || "Non renseigné" }}
                        </p>

                        <p>
                            <strong>Date de la demande :</strong>
                            {{ formaterDate(demandeSelectionnee.date_demande) }}
                        </p>

                        <!-- NUMÉRO DU DOCUMENT NON AFFICHÉ -->

                        <p v-if="demandeSelectionnee.date_delivrance">
                            <strong>Date de délivrance :</strong>
                            {{ formaterDate(demandeSelectionnee.date_delivrance) }}
                        </p>

                        <p v-if="demandeSelectionnee.motif_refus">
                            <strong>Motif du refus :</strong>
                            {{ demandeSelectionnee.motif_refus }}
                        </p>
                    </div>

                    <div class="dip-footer">
                        <button
                            type="button"
                            class="btn-annuler"
                            @click="fermerModal"
                        >
                            Fermer
                        </button>
                    </div>
                </div>
            </div>

            <!-- MODIFICATION DE LA DEMANDE -->
            <div
                v-if="demandeSelectionnee && mode === 'modifier'"
                class="dip-overlay"
                @click.self="fermerModal"
            >
                <div class="dip-modal">

                    <div class="dip-header">
                        <h2>Modifier ma demande</h2>

                        <button
                            type="button"
                            class="btn-fermer"
                            @click="fermerModal"
                        >
                            ×
                        </button>
                    </div>

                    <div class="formulaire">

                        <div>
                            <label>Document souhaité *</label>

                            <select v-model="formModif.type_document">
                                <option value="Diplome">Diplôme</option>
                                <option value="Attestation">Attestation</option>
                            </select>
                        </div>

                        <div class="form-grid">

                            <div>
                                <label>Prénom *</label>
                                <input
                                    v-model.trim="formModif.prenom"
                                    type="text"
                                >
                            </div>

                            <div>
                                <label>Nom *</label>
                                <input
                                    v-model.trim="formModif.nom"
                                    type="text"
                                >
                            </div>

                            <div>
                                <label>Date de naissance *</label>
                                <input
                                    v-model="formModif.date_naissance"
                                    type="date"
                                >
                            </div>

                            <div>
                                <label>Lieu de naissance *</label>
                                <input
                                    v-model.trim="formModif.lieu_naissance"
                                    type="text"
                                >
                            </div>

                            <div>
                                <label>Téléphone *</label>
                                <input
                                    v-model.trim="formModif.telephone"
                                    type="tel"
                                >
                            </div>

                            <div>
                                <label>Adresse *</label>
                                <input
                                    v-model.trim="formModif.adresse"
                                    type="text"
                                >
                            </div>

                            <div>
                                <label>Fonction</label>
                                <input
                                    v-model.trim="formModif.fonction"
                                    type="text"
                                >
                            </div>

                            <div>
                                <label>Formation suivie *</label>
                                <input
                                    v-model.trim="formModif.formation"
                                    type="text"
                                >
                            </div>

                            <div>
                                <label>Durée de la formation</label>
                                <input
                                    v-model.trim="formModif.duree_formation"
                                    type="text"
                                >
                            </div>

                            <div>
                                <label>Période de formation</label>
                                <input
                                    v-model.trim="formModif.periode_formation"
                                    type="text"
                                >
                            </div>



                            <div>
                                <label>Année académique</label>
                                <input
                                    v-model.trim="formModif.annee_academique"
                                    type="text"
                                >
                            </div>

                            <div>
                                <label>Lieu de la demande</label>
                                <input
                                    v-model.trim="formModif.lieu_demande"
                                    type="text"
                                >
                            </div>

                        </div>

                        <p v-if="erreurModif" class="message-erreur">
                            {{ erreurModif }}
                        </p>

                        <div class="dip-footer">
                            <button
                                type="button"
                                class="btn-annuler"
                                @click="fermerModal"
                            >
                                Annuler
                            </button>

                            <button
                                type="button"
                                class="btn-enregistrer"
                                @click="enregistrerModification"
                                :disabled="enregistrement"
                            >
                                {{
                                    enregistrement
                                        ? "Enregistrement..."
                                        : "Enregistrer"
                                }}
                            </button>
                        </div>

                    </div>
                </div>
            </div>

        </Teleport>
    </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from "vue";
import { useRouter } from "vue-router";
import api from "@/api/api";

const router = useRouter();

const demandes = ref([]);
const chargement = ref(false);
const erreur = ref("");
const message = ref("");

const infosChargees = ref(false);
const peutFaireDemande = ref(false);
const raisonBlocage = ref(null);

const demandeSelectionnee = ref(null);
const mode = ref("");
const enregistrement = ref(false);
const erreurModif = ref("");

const formModif = reactive({
    type_document: "",
    prenom: "",
    nom: "",
    date_naissance: "",
    lieu_naissance: "",
    telephone: "",
    adresse: "",
    fonction: "",
    formation: "",
    duree_formation: "",
    periode_formation: "",
    annee_academique: "",
    lieu_demande: ""
});

// Adresse du stockage Laravel
const URL_STOCKAGE = "http://127.0.0.1:8000/storage/";

// Récupérer les demandes de l'apprenant connecté
const chargerDemandes = async () => {
    chargement.value = true;
    erreur.value = "";

    try {
        const reponse = await api.get("/auth/diplomes/mes-demandes");
        const donnees = reponse.data;

        if (Array.isArray(donnees)) {
            demandes.value = donnees;
        } else if (Array.isArray(donnees.data)) {
            demandes.value = donnees.data;
        } else if (Array.isArray(donnees.demandes)) {
            demandes.value = donnees.demandes;
        } else {
            demandes.value = [];
        }

        if (!Array.isArray(donnees)) {
            peutFaireDemande.value =
                donnees.peut_faire_demande === true;

            raisonBlocage.value =
                donnees.raison_blocage || null;

            infosChargees.value = true;
        }

    } catch (error) {
        console.error("Erreur chargement des demandes :", error);

        erreur.value =
            error.response?.data?.message ||
            "Impossible de charger vos demandes. Veuillez réessayer.";

    } finally {
        chargement.value = false;
    }
};

// Message affiché quand l'apprenant ne peut pas faire une demande
const messageBlocage = computed(() => {
    if (raisonBlocage.value === "demande_existante") {
        return "Vous avez déjà effectué une demande. Vous pouvez télécharger votre document autant de fois que vous le souhaitez dès qu'il est validé.";
    }

    return "Votre formation n'est pas encore terminée. Le bouton « Demander mon diplôme » apparaîtra dès que le centre l'aura marquée comme terminée.";
});

// Compter les demandes selon leur statut
const compterStatut = (statut) => {
    return demandes.value.filter(
        demande => demande.statut === statut
    ).length;
};

// Traduire les statuts
const libelleStatut = (statut) => {
    const statuts = {
        en_attente: "En attente",
        valide: "Validée",
        refuse: "Refusée",
        retire: "Retirée"
    };

    return statuts[statut] || statut || "Inconnu";
};

// Formater une date
const formaterDate = (date) => {
    if (!date) return "—";

    const [annee, mois, jour] = String(date)
        .slice(0, 10)
        .split("-");

    return `${jour}/${mois}/${annee}`;
};

// Vérifier si le document peut être téléchargé
const peutTelecharger = (demande) => {
    return (
        (demande.statut === "valide" ||
            demande.statut === "retire") &&
        !!demande.fichier_pdf
    );
};

// Compter les documents prêts
const documentsPrets = computed(() => {
    return demandes.value.filter(
        demande => peutTelecharger(demande)
    ).length;
});

// Ouvrir un fichier du stockage
const ouvrirFichier = (chemin) => {
    if (!chemin) return;

    const url = /^https?:\/\//i.test(chemin)
        ? chemin
        : URL_STOCKAGE + chemin.replace(/^\/+/, "");

    window.open(url, "_blank");
};

// Télécharger le diplôme ou l'attestation
const telechargerDocument = (demande) => {
    if (!peutTelecharger(demande)) {
        erreur.value =
            "Le document officiel n'est pas encore disponible.";
        return;
    }

    ouvrirFichier(demande.fichier_pdf);
};

// Voir les détails
const voirDetails = (demande) => {
    demandeSelectionnee.value = demande;
    mode.value = "details";
};

// Ouvrir la modification
const ouvrirModification = (demande) => {
    if (demande.statut !== "en_attente") return;

    demandeSelectionnee.value = demande;
    mode.value = "modifier";
    erreurModif.value = "";

    formModif.type_document = demande.type_document || "";
    formModif.prenom = demande.prenom || "";
    formModif.nom = demande.nom || "";

    formModif.date_naissance = demande.date_naissance
        ? String(demande.date_naissance).slice(0, 10)
        : "";

    formModif.lieu_naissance = demande.lieu_naissance || "";
    formModif.telephone = demande.telephone || "";
    formModif.adresse = demande.adresse || "";
    formModif.fonction = demande.fonction || "";
    formModif.formation = demande.formation || "";
    formModif.duree_formation = demande.duree_formation || "";
    formModif.periode_formation = demande.periode_formation || "";
    formModif.annee_academique = demande.annee_academique || "";
    formModif.lieu_demande = demande.lieu_demande || "";
};

// Enregistrer la modification
const enregistrerModification = async () => {
    erreurModif.value = "";

    if (
        !formModif.prenom ||
        !formModif.nom ||
        !formModif.date_naissance ||
        !formModif.lieu_naissance ||
        !formModif.telephone ||
        !formModif.adresse ||
        !formModif.formation
    ) {
        erreurModif.value =
            "Veuillez remplir tous les champs obligatoires (*).";
        return;
    }

    enregistrement.value = true;

    try {
        const reponse = await api.put(
            `/auth/diplomes/${demandeSelectionnee.value.id}/modifier-demande`,
            { ...formModif }
        );

        message.value =
            reponse.data.message ||
            "Votre demande a été modifiée avec succès.";

        fermerModal();
        await chargerDemandes();

    } catch (error) {
        console.error("Erreur modification demande :", error);

        const erreursValidation = error.response?.data?.errors;

        if (erreursValidation) {
            erreurModif.value = Object.values(erreursValidation)
                .flat()
                .join(" ");
        } else {
            erreurModif.value =
                error.response?.data?.message ||
                "Impossible de modifier la demande.";
        }

    } finally {
        enregistrement.value = false;
    }
};

// Fermer les fenêtres
const fermerModal = () => {
    demandeSelectionnee.value = null;
    mode.value = "";
    erreurModif.value = "";
};

// Aller vers le formulaire de demande
const nouvelleDemande = () => {
    if (!peutFaireDemande.value) return;

    router.push("/espace-apprenant/diplomes/demander");
};

// Charger les demandes au chargement de la page
onMounted(() => {
    chargerDemandes();
});
</script>

<style scoped>
* {
    box-sizing: border-box;
}

/* PAGE GÉNÉRALE */
.page-container {
    width: 100%;
    max-width: 1250px;
    margin: 0 auto;
    padding: 35px 25px;
    color: #263445;
    font-family: "Segoe UI", Arial, sans-serif;
}

/* EN-TÊTE */
.page-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    margin-bottom: 30px;
    flex-wrap: wrap;
}

.page-header h1 {
    color: #173b63;
    font-size: 28px;
    font-weight: 750;
    margin: 0 0 10px;
}

.page-header p {
    color: #718096;
    font-size: 15px;
    margin: 0;
    line-height: 1.6;
}

/* BOUTON PRINCIPAL */
.new-btn {
    background: #198754;
    color: white;
    border: none;
    padding: 13px 22px;
    border-radius: 9px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.3s ease;
}

.new-btn:hover {
    background: #146c43;
    transform: translateY(-2px);
    box-shadow: 0 5px 14px rgba(25, 135, 84, 0.2);
}

.info-demande {
    background: #fff8e6;
    color: #946200;
    padding: 12px 17px;
    border-left: 4px solid #e5a000;
    border-radius: 6px;
    font-size: 13px;
    max-width: 480px;
    line-height: 1.5;
}

/* STATISTIQUES */
.stats-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    margin-bottom: 30px;
}

.stat-card {
    background: #ffffff;
    padding: 23px;
    border-radius: 12px;
    border: 1px solid #e8edf3;
    box-shadow: 0 3px 12px rgba(0, 0, 0, 0.04);
    display: flex;
    flex-direction: column;
    gap: 12px;
    transition: 0.3s ease;
}

.stat-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 7px 18px rgba(0, 0, 0, 0.08);
}

.stat-card span {
    font-size: 14px;
    color: #718096;
    font-weight: 500;
}

.stat-card strong {
    font-size: 30px;
    color: #173b63;
    font-weight: 750;
}

.stat-card.pending {
    border-left: 4px solid #e9a23b;
}

.stat-card.validated {
    border-left: 4px solid #198754;
}

.stat-card.refused {
    border-left: 4px solid #dc3545;
}

/* ALERTES */
.alert {
    padding: 14px 18px;
    border-radius: 8px;
    margin-bottom: 18px;
    font-size: 14px;
    line-height: 1.5;
}

.alert.success {
    background: #e9f7ef;
    color: #176b3a;
    border: 1px solid #c5ead3;
}

.alert.error {
    background: #fff0f0;
    color: #b42332;
    border: 1px solid #f5c6cb;
}

.alert.ready {
    background: #eaf3ff;
    color: #18549a;
    border: 1px solid #c8ddf8;
}

/* CHARGEMENT */
.loading {
    text-align: center;
    padding: 45px 20px;
    color: #718096;
    font-size: 15px;
}

.loader {
    display: inline-block;
    width: 19px;
    height: 19px;
    margin-right: 9px;
    vertical-align: middle;
    border: 3px solid #dce7f1;
    border-top-color: #198754;
    border-radius: 50%;
    animation: tourner 0.8s linear infinite;
}

@keyframes tourner {
    to {
        transform: rotate(360deg);
    }
}

/* CONTENU PRINCIPAL */
.content-card {
    background: #ffffff;
    border-radius: 13px;
    border: 1px solid #e8edf3;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.04);
    padding: 25px;
}

.section-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 15px;
    margin-bottom: 23px;
    flex-wrap: wrap;
}

.section-header h2 {
    color: #173b63;
    font-size: 19px;
    font-weight: 700;
    margin: 0;
}

.refresh-btn {
    background: #edf4fc;
    color: #245b91;
    border: 1px solid #d6e5f5;
    border-radius: 7px;
    padding: 9px 16px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.3s;
}

.refresh-btn:hover {
    background: #dceafa;
}

/* ÉTAT VIDE */
.empty-state {
    text-align: center;
    padding: 55px 20px;
}

.empty-icon {
    font-size: 50px;
    margin-bottom: 15px;
}

.empty-state h3 {
    color: #173b63;
    font-size: 20px;
    margin-bottom: 10px;
}

.empty-state p {
    color: #718096;
    font-size: 14px;
    line-height: 1.7;
    max-width: 550px;
    margin: 0 auto 22px;
}

/* TABLEAU */
.table-container {
    width: 100%;
    overflow-x: auto;
    border-radius: 12px;
    border: 1px solid #e8edf3;
}

.table-container table {
    width: 100%;
    min-width: 0;
    table-layout: auto !important;
    border-collapse: separate;
    border-spacing: 0;
    text-align: left;
}

.table-container thead {
    background: #173b63;
}

.table-container th {
    padding: 14px 10px;
    color: #ffffff;
    font-size: 9px;
    font-weight: 900;
    text-transform: uppercase;
    letter-spacing: 0.02em;
    line-height: 1.3;
    white-space: nowrap !important;
    width: auto !important;
}

.table-container td {
    padding: 14px 10px;
    color: #526477;
    font-size: 12.5px;
    line-height: 1.5;
    border-bottom: 1px solid #edf0f4;
    vertical-align: middle;
    white-space: nowrap;
}

/* Colonne N° masquée */
.table-container th:first-child,
.table-container td:first-child {
    display: none !important;
}

/* Seule la formation peut passer à la ligne */
.table-container td:nth-child(3) {
    white-space: normal;
    min-width: 110px;
}

/* Le motif de refus peut passer à la ligne */
.table-container td:nth-child(6) .motif {
    white-space: normal;
    display: block;
    min-width: 140px;
}

.table-container th:nth-child(2),
.table-container td:nth-child(2) {
    padding-left: 18px;
}

.table-container th:last-child,
.table-container td:last-child {
    padding-right: 18px;
}

.table-container tbody tr:last-child td {
    border-bottom: none;
}

.table-container tbody tr {
    transition: background 0.2s;
}

.table-container tbody tr:hover {
    background: #f5f9fd;
}

.table-container td strong {
    color: #263f5b;
    font-weight: 650;
}

/* STATUTS */
.status {
    display: inline-block;
    padding: 6px 14px;
    border-radius: 20px;
    font-size: 11.5px;
    font-weight: 700;
    white-space: nowrap;
    letter-spacing: 0.02em;
}

.status.en_attente {
    background: #fff3d6;
    color: #a66b00;
}

.status.valide {
    background: #dff5e7;
    color: #167343;
}

.status.refuse {
    background: #fde5e7;
    color: #c52d3b;
}

.status.retire {
    background: #e3edfc;
    color: #245b9b;
}

.motif {
    color: #c52d3b;
    font-size: 12px;
    white-space: normal;
}

.info-delivrance {
    color: #16804a;
    font-size: 11.5px;
    font-weight: 600;
    white-space: nowrap;
}

.info-attente {
    color: #a66b00;
    font-size: 11.5px;
    font-weight: 600;
    white-space: nowrap;
}

/* BOUTONS D'ACTION */
.actions {
    display: grid;
    grid-template-columns: repeat(2, 84px);
    gap: 6px;
}

.actions button {
    width: 100%;
    min-height: 30px;
    border: none;
    border-radius: 8px;
    padding: 6px 4px;
    font-size: 10.5px;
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
    background: #e8f1fc;
    color: #245b91;
}

.btn-voir:hover {
    background: #cfe2fa;
}

.btn-modifier {
    background: #fff3d6;
    color: #946200;
}

.btn-modifier:hover:not(:disabled) {
    background: #ffe4a8;
}

.btn-lettre {
    background: #f0eaff;
    color: #7042a5;
}

.btn-lettre:hover:not(:disabled) {
    background: #e0d2fa;
}

.btn-download {
    background: #198754;
    color: #ffffff;
}

.btn-download:hover:not(:disabled) {
    background: #146c43;
}

.actions button:disabled {
    opacity: 0.42;
    cursor: not-allowed;
    filter: grayscale(35%);
}

/* FENÊTRES MODALES */
.dip-overlay {
    position: fixed;
    inset: 0;
    background: rgba(12, 28, 45, 0.65);
    backdrop-filter: blur(4px);
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    z-index: 9999;
    overflow-y: auto;
}

.dip-modal {
    width: 100%;
    max-width: 750px;
    max-height: 90vh;
    overflow-y: auto;
    background: #ffffff;
    border-radius: 14px;
    box-shadow: 0 15px 50px rgba(0, 0, 0, 0.2);
    animation: modalAppear 0.25s ease;
}

@keyframes modalAppear {
    from {
        opacity: 0;
        transform: translateY(15px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.dip-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 21px 25px;
    background: #173b63;
    color: #ffffff;
    border-radius: 14px 14px 0 0;
}

.dip-header h2 {
    margin: 0;
    font-size: 19px;
    font-weight: 650;
}

.btn-fermer {
    background: rgba(255, 255, 255, 0.15);
    border: none;
    color: white;
    width: 34px;
    height: 34px;
    border-radius: 50%;
    font-size: 24px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
}

.btn-fermer:hover {
    background: rgba(255, 255, 255, 0.3);
}

/* DÉTAILS */
.details-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0 25px;
    padding: 25px;
}

.details-grid p {
    margin: 0;
    padding: 13px 0;
    border-bottom: 1px solid #edf0f4;
    color: #596b7d;
    font-size: 13px;
    line-height: 1.6;
    overflow-wrap: anywhere;
}

.details-grid strong {
    color: #173b63;
}

/* FORMULAIRE */
.formulaire {
    padding: 25px;
}

.formulaire label {
    display: block;
    color: #34495e;
    font-size: 13px;
    font-weight: 650;
    margin-bottom: 8px;
}

.formulaire select,
.formulaire input {
    width: 100%;
    padding: 11px 13px;
    border: 1px solid #dce3eb;
    border-radius: 7px;
    outline: none;
    background: #ffffff;
    color: #334155;
    font-size: 13px;
    transition: 0.25s;
}

.formulaire select:focus,
.formulaire input:focus {
    border-color: #2876bd;
    box-shadow: 0 0 0 3px rgba(40, 118, 189, 0.12);
}

.form-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 19px;
    margin-top: 20px;
}

.message-erreur {
    background: #fff0f0;
    color: #bd2636;
    padding: 12px;
    border-radius: 7px;
    font-size: 13px;
    margin-top: 18px;
}

/* PIED DES MODALES */
.dip-footer {
    display: flex;
    justify-content: flex-end;
    gap: 10px;
    padding: 18px 25px;
    border-top: 1px solid #edf0f4;
}

.dip-footer button {
    padding: 10px 20px;
    border-radius: 7px;
    border: none;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    transition: 0.25s;
}

.btn-annuler {
    background: #edf0f4;
    color: #526477;
}

.btn-annuler:hover {
    background: #dce2e9;
}

.btn-enregistrer {
    background: #198754;
    color: #ffffff;
}

.btn-enregistrer:hover {
    background: #146c43;
}

.btn-enregistrer:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

/* TABLETTE */
@media (max-width: 900px) {
    .stats-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .page-header h1 {
        font-size: 24px;
    }

    .content-card {
        padding: 20px;
    }
}

/* MOBILE */
@media (max-width: 600px) {
    .page-container {
        padding: 22px 14px;
    }

    .page-header {
        align-items: flex-start;
        flex-direction: column;
    }

    .page-header h1 {
        font-size: 21px;
    }

    .page-header p {
        font-size: 13px;
    }

    .new-btn {
        width: 100%;
    }

    .stats-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
    }

    .stat-card {
        padding: 15px;
    }

    .stat-card span {
        font-size: 12px;
    }

    .stat-card strong {
        font-size: 24px;
    }

    .content-card {
        padding: 15px;
    }

    .section-header h2 {
        font-size: 16px;
    }

    .details-grid,
    .form-grid {
        grid-template-columns: 1fr;
    }

    .dip-overlay {
        padding: 10px;
    }

    .dip-header {
        padding: 17px;
    }

    .dip-header h2 {
        font-size: 16px;
    }

    .details-grid,
    .formulaire {
        padding: 18px;
    }

    .dip-footer {
        padding: 15px 18px;
    }
}
</style>




