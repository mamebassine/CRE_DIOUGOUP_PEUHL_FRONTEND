<template>
    <div class="statistiques-page">

        <!-- ================= BANDEAU D'EN-TÊTE ================= -->
        <header class="hero">
            <span class="hero-deco hero-deco-1"></span>
            <span class="hero-deco hero-deco-2"></span>

            <div class="hero-haut">
                <div class="hero-texte">
                    <span class="hero-etiquette">
                        <i class="fas fa-chart-line"></i>
                        Tableau de bord
                    </span>

                    <h1>Tableau des statistiques</h1>

                    <p>
                        Suivez en un coup d'œil l'activité du CRE Diougoup Peuhl :
                        apprenants, inscriptions, formations et documents délivrés.
                    </p>

                    <span v-if="dateActualisation" class="chip-date">
                        <i class="fas fa-clock"></i>
                        Mis à jour le {{ dateActualisation }}
                    </span>
                </div>

                <div class="header-actions">
                    <button
                        class="btn-hero btn-principal"
                        @click="chargerStatistiques"
                        :disabled="chargement"
                    >
                        <i class="fas fa-sync-alt" :class="{ 'fa-spin': chargement }"></i>
                        Actualiser
                    </button>

                    <button
                        class="btn-hero"
                        @click="exporterExcel"
                        :disabled="chargement || !!erreur"
                    >
                        <i class="fas fa-file-excel"></i>
                        Excel
                    </button>

                    <button
                        class="btn-hero"
                        @click="exporterPDF"
                        :disabled="chargement || !!erreur"
                    >
                        <i class="fas fa-file-pdf"></i>
                        PDF
                    </button>
                </div>
            </div>

            <!-- Indicateurs clés -->
            <div v-if="!chargement && !erreur" class="hero-stats">

                <div class="hero-stat">
                    <span>Taux de validation</span>
                    <strong>{{ tauxValidation }} %</strong>
                    <div class="mini-barre">
                        <div :style="{ width: tauxValidation + '%' }"></div>
                    </div>
                    <small>Inscriptions validées sur le total</small>
                </div>

                <div class="hero-stat">
                    <span>Part des femmes</span>
                    <strong>{{ partFemmes }} %</strong>
                    <div class="mini-barre">
                        <div :style="{ width: partFemmes + '%' }"></div>
                    </div>
                    <small>Parmi les apprenants</small>
                </div>

                <div class="hero-stat">
                    <span>À traiter</span>
                    <strong>{{ nombre(indicateurs.inscriptions_en_attente) }}</strong>
                    <div class="mini-barre">
                        <div
                            :style="{
                                width: pourcentage(
                                    indicateurs.inscriptions_en_attente,
                                    indicateurs.total_inscriptions
                                ) + '%'
                            }"
                        ></div>
                    </div>
                    <small>Inscriptions en attente</small>
                </div>

            </div>
        </header>


        <!-- ================= CHARGEMENT ================= -->
        <div v-if="chargement" class="squelette">
            <div class="squelette-grille">
                <div v-for="n in 8" :key="n" class="bloc-squelette carte-sq"></div>
            </div>

            <div class="squelette-graphiques">
                <div class="bloc-squelette grand-sq"></div>
                <div class="bloc-squelette grand-sq"></div>
            </div>
        </div>

        <!-- ================= ERREUR ================= -->
        <div v-else-if="erreur" class="message-erreur">
            <span class="erreur-icone">
                <i class="fas fa-exclamation-circle"></i>
            </span>

            <p>{{ erreur }}</p>

            <button @click="chargerStatistiques">Réessayer</button>
        </div>

        <template v-else>

            <!-- ================= INDICATEURS ================= -->
            <div class="stats-grid">

                <div
                    v-for="(carte, index) in cartes"
                    :key="carte.cle"
                    class="stat-card"
                    :class="carte.couleur"
                    :style="{ '--i': index }"
                >
                    <div class="stat-icon">
                        <i class="fas" :class="carte.icone"></i>
                    </div>

                    <div class="stat-info">
                        <span>{{ carte.libelle }}</span>
                        <h2>{{ nombre(affiches[carte.cle]) }}</h2>
                        <small>{{ carte.detail }}</small>
                    </div>
                </div>

            </div>


            <!-- ================= GRAPHIQUES ================= -->
            <div class="charts-grid">

                <!-- INSCRIPTIONS PAR MOIS -->
                <section class="chart-card col-8" style="--i: 8">

                    <div class="section-title">
                        <div class="titre-icone">
                            <span class="icone-rond blue">
                                <i class="fas fa-chart-bar"></i>
                            </span>

                            <div>
                                <h3>Évolution des inscriptions</h3>
                                <p>Inscriptions enregistrées par mois</p>
                            </div>
                        </div>

                        <div v-if="inscriptionsParMois.length" class="chips">
                            <span class="chip">
                                <strong>{{ nombre(totalPeriode) }}</strong> au total
                            </span>

                            <span v-if="moisRecord" class="chip chip-vert">
                                Pic : {{ nomMois(moisRecord.mois) }}
                                ({{ nombre(moisRecord.total) }})
                            </span>
                        </div>
                    </div>

                    <div v-if="inscriptionsParMois.length" class="bar-chart">
                        <div
                            v-for="(item, index) in inscriptionsParMois"
                            :key="item.mois"
                            class="bar-item"
                            :style="{ '--i': index }"
                            :title="`${nomMois(item.mois)} : ${item.total} inscription(s)`"
                        >
                            <div class="bar-colonne">
                                <div
                                    class="bar-fill"
                                    :style="{ height: hauteur(item.total, inscriptionsParMois) + '%' }"
                                >
                                    <span class="bar-value">{{ item.total }}</span>
                                </div>
                            </div>

                            <span class="bar-label">{{ nomMois(item.mois) }}</span>
                        </div>
                    </div>

                    <div v-else class="empty-chart">
                        Aucune inscription enregistrée pour cette période.
                    </div>

                </section>


                <!-- RÉPARTITION PAR SEXE -->
                <section class="chart-card col-4" style="--i: 9">

                    <div class="section-title">
                        <div class="titre-icone">
                            <span class="icone-rond pink">
                                <i class="fas fa-venus-mars"></i>
                            </span>

                            <div>
                                <h3>Répartition par sexe</h3>
                                <p>Effectif des apprenants</p>
                            </div>
                        </div>
                    </div>

                    <div v-if="repartitionSexe.length" class="donut-bloc">

                        <div class="donut" :style="{ background: degradeSexe }">
                            <div class="donut-centre">
                                <strong>{{ nombre(totalSexe) }}</strong>
                                <span>Apprenants</span>
                            </div>
                        </div>

                        <ul class="legende">
                            <li v-for="item in repartitionSexe" :key="item.sexe">
                                <span
                                    class="point"
                                    :style="{ background: couleurSexe(item.sexe) }"
                                ></span>

                                <span class="legende-nom">{{ item.sexe }}</span>
                                <strong>{{ nombre(item.total) }}</strong>
                                <em>{{ pourcentage(item.total, totalSexe) }} %</em>
                            </li>
                        </ul>

                    </div>

                    <div v-else class="empty-chart">
                        Aucune donnée disponible.
                    </div>

                </section>


                <!-- ÉTAT DES INSCRIPTIONS -->
                <section class="chart-card col-5" style="--i: 10">

                    <div class="section-title">
                        <div class="titre-icone">
                            <span class="icone-rond orange">
                                <i class="fas fa-chart-pie"></i>
                            </span>

                            <div>
                                <h3>État des inscriptions</h3>
                                <p>Répartition selon le statut</p>
                            </div>
                        </div>
                    </div>

                    <div v-if="repartitionStatuts.length" class="donut-bloc">

                        <div class="donut" :style="{ background: degradeStatuts }">
                            <div class="donut-centre">
                                <strong>{{ nombre(totalStatuts) }}</strong>
                                <span>Inscriptions</span>
                            </div>
                        </div>

                        <ul class="legende">
                            <li v-for="item in repartitionStatuts" :key="item.statut">
                                <span
                                    class="point"
                                    :style="{ background: couleurStatut(classeStatut(item.statut)) }"
                                ></span>

                                <span class="legende-nom">{{ item.statut }}</span>
                                <strong>{{ nombre(item.total) }}</strong>
                                <em>{{ pourcentage(item.total, totalStatuts) }} %</em>
                            </li>
                        </ul>

                    </div>

                    <div v-else class="empty-chart">
                        Aucun statut disponible.
                    </div>

                    <!-- Comptes utilisateurs -->
                    <div class="comptes">

                        <div class="comptes-entete">
                            <h4>Comptes utilisateurs</h4>
                            <span>{{ nombre(indicateurs.total_utilisateurs) }} au total</span>
                        </div>

                        <div class="comptes-barre">
                            <div
                                class="comptes-actifs"
                                :style="{
                                    width: pourcentage(
                                        indicateurs.utilisateurs_actifs,
                                        indicateurs.total_utilisateurs
                                    ) + '%'
                                }"
                            ></div>
                        </div>

                        <div class="comptes-legende">
                            <span>
                                <i class="point vert"></i>
                                Actifs
                                <strong>{{ nombre(indicateurs.utilisateurs_actifs) }}</strong>
                            </span>

                            <span>
                                <i class="point rouge"></i>
                                Inactifs
                                <strong>{{ nombre(indicateurs.utilisateurs_inactifs) }}</strong>
                            </span>
                        </div>

                    </div>

                </section>


                <!-- INSCRIPTIONS PAR FORMATION -->
                <section class="chart-card col-7" style="--i: 11">

                    <div class="section-title">
                        <div class="titre-icone">
                            <span class="icone-rond green">
                                <i class="fas fa-book"></i>
                            </span>

                            <div>
                                <h3>Inscriptions par formation</h3>
                                <p>Classement des formations les plus demandées</p>
                            </div>
                        </div>
                    </div>

                    <div v-if="formationsTriees.length" class="formation-list">

                        <div
                            v-for="(item, index) in formationsAffichees"
                            :key="item.formation"
                            class="formation-item"
                        >
                            <span class="rang" :class="'rang-' + (index + 1)">
                                {{ index + 1 }}
                            </span>

                            <div class="formation-corps">
                                <div class="formation-info">
                                    <span class="formation-nom">{{ item.formation }}</span>

                                    <span class="formation-chiffres">
                                        <strong>{{ nombre(item.total) }}</strong>
                                        <em>
                                            {{ pourcentage(item.total, totalFormations) }} %
                                        </em>
                                    </span>
                                </div>

                                <div class="progress-track">
                                    <div
                                        class="progress-fill formation-fill"
                                        :style="{ width: pourcentage(item.total, maximumFormation) + '%' }"
                                    ></div>
                                </div>
                            </div>
                        </div>

                        <button
                            v-if="formationsTriees.length > 6"
                            type="button"
                            class="btn-voir-plus"
                            @click="toutesFormations = !toutesFormations"
                        >
                            {{ toutesFormations
                                ? "Réduire la liste"
                                : `Afficher tout (${formationsTriees.length})` }}
                        </button>

                    </div>

                    <div v-else class="empty-chart">
                        Aucune formation disponible.
                    </div>

                </section>

            </div>

        </template>
    </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, onBeforeUnmount } from "vue";
import * as XLSX from "xlsx";
import api from "@/api/api";

const chargement = ref(false);
const erreur = ref("");
const dateActualisation = ref("");
const toutesFormations = ref(false);

const indicateurs = ref({
    total_apprenants: 0,
    total_inscriptions: 0,
    inscriptions_validees: 0,
    inscriptions_en_attente: 0,
    apprenants_en_formation: 0,
    total_formations: 0,
    total_documents_delivres: 0,
    total_utilisateurs: 0,
    utilisateurs_actifs: 0,
    utilisateurs_inactifs: 0,
});

// Valeurs affichées (elles montent progressivement jusqu'au vrai chiffre)
const affiches = reactive({
    total_apprenants: 0,
    total_inscriptions: 0,
    inscriptions_validees: 0,
    inscriptions_en_attente: 0,
    apprenants_en_formation: 0,
    total_formations: 0,
    total_documents_delivres: 0,
    total_utilisateurs: 0,
    utilisateurs_actifs: 0,
    utilisateurs_inactifs: 0,
});

const repartitionSexe = ref([]);
const inscriptionsParFormation = ref([]);
const inscriptionsParMois = ref([]);
const repartitionStatuts = ref([]);

// Les 8 cartes d'indicateurs
const cartes = computed(() => [
    {
        cle: "total_apprenants",
        libelle: "Total apprenants",
        detail: "Apprenants enregistrés",
        icone: "fa-user-graduate",
        couleur: "blue"
    },
    {
        cle: "total_inscriptions",
        libelle: "Total inscriptions",
        detail: "Toutes les inscriptions",
        icone: "fa-clipboard-list",
        couleur: "green"
    },
    {
        cle: "inscriptions_en_attente",
        libelle: "En attente",
        detail: "Inscriptions à traiter",
        icone: "fa-hourglass-half",
        couleur: "orange"
    },
    {
        cle: "inscriptions_validees",
        libelle: "Inscriptions validées",
        detail: "Dossiers acceptés",
        icone: "fa-check-circle",
        couleur: "purple"
    },
    {
        cle: "apprenants_en_formation",
        libelle: "En formation",
        detail: "Apprenants en cours",
        icone: "fa-book-open",
        couleur: "teal"
    },
    {
        cle: "total_documents_delivres",
        libelle: "Documents délivrés",
        detail: "Diplômes et attestations",
        icone: "fa-certificate",
        couleur: "red"
    },
    {
        cle: "total_formations",
        libelle: "Formations actives",
        detail: "Formations disponibles",
        icone: "fa-graduation-cap",
        couleur: "dark"
    },
    {
        cle: "total_utilisateurs",
        libelle: "Utilisateurs",
        detail: "Comptes enregistrés",
        icone: "fa-users-cog",
        couleur: "gray"
    }
]);

/* ---------- CALCULS ---------- */

const totalSexe = computed(() =>
    repartitionSexe.value.reduce(
        (total, item) => total + Number(item.total || 0),
        0
    )
);

const totalStatuts = computed(() =>
    repartitionStatuts.value.reduce(
        (total, item) => total + Number(item.total || 0),
        0
    )
);

const totalFormations = computed(() =>
    inscriptionsParFormation.value.reduce(
        (total, item) => total + Number(item.total || 0),
        0
    )
);

const maximumFormation = computed(() =>
    Math.max(
        1,
        ...inscriptionsParFormation.value.map(item => Number(item.total || 0))
    )
);

// Formations classées de la plus demandée à la moins demandée
const formationsTriees = computed(() =>
    [...inscriptionsParFormation.value].sort(
        (a, b) => Number(b.total || 0) - Number(a.total || 0)
    )
);

const formationsAffichees = computed(() =>
    toutesFormations.value
        ? formationsTriees.value
        : formationsTriees.value.slice(0, 6)
);

const totalPeriode = computed(() =>
    inscriptionsParMois.value.reduce(
        (total, item) => total + Number(item.total || 0),
        0
    )
);

// Mois avec le plus d'inscriptions
const moisRecord = computed(() => {
    if (!inscriptionsParMois.value.length) return null;

    return inscriptionsParMois.value.reduce(
        (meilleur, item) =>
            Number(item.total || 0) > Number(meilleur.total || 0)
                ? item
                : meilleur
    );
});

const tauxValidation = computed(() =>
    pourcentage(
        indicateurs.value.inscriptions_validees,
        indicateurs.value.total_inscriptions
    )
);

const partFemmes = computed(() => {
    const femmes = repartitionSexe.value.find(item => item.sexe === "Femmes");

    return pourcentage(femmes?.total, totalSexe.value);
});

/* ---------- COULEURS ET ANNEAUX ---------- */

function couleurSexe(sexe) {
    if (sexe === "Femmes") return "#ec6aa5";
    if (sexe === "Hommes") return "#3B5998";

    return "#94a3b8";
}

function classeStatut(statut) {
    const valeur = String(statut || "").toLowerCase();

    if (valeur.includes("valid")) return "valide";
    if (valeur.includes("attente")) return "attente";
    if (valeur.includes("refus")) return "refuse";
    if (valeur.includes("cours")) return "cours";

    return "autre";
}

function couleurStatut(classe) {
    const couleurs = {
        valide: "#2E7D32",
        attente: "#f59e0b",
        refuse: "#ef4444",
        cours: "#3B5998",
        autre: "#94a3b8"
    };

    return couleurs[classe] || couleurs.autre;
}

// Construit le dégradé conique d'un anneau
function construireDegrade(items, couleurDe) {
    const total = items.reduce(
        (somme, item) => somme + Number(item.total || 0),
        0
    );

    if (!total) return "conic-gradient(#e8edf4 0 100%)";

    let debut = 0;
    const segments = [];

    items.forEach((item) => {
        const part = (Number(item.total || 0) / total) * 100;
        const fin = debut + part;

        segments.push(`${couleurDe(item)} ${debut}% ${fin}%`);

        debut = fin;
    });

    return `conic-gradient(${segments.join(", ")})`;
}

const degradeSexe = computed(() =>
    construireDegrade(repartitionSexe.value, item => couleurSexe(item.sexe))
);

const degradeStatuts = computed(() =>
    construireDegrade(repartitionStatuts.value, item =>
        couleurStatut(classeStatut(item.statut))
    )
);

/* ---------- OUTILS D'AFFICHAGE ---------- */

function nombre(valeur) {
    return Number(valeur || 0).toLocaleString("fr-FR");
}

function pourcentage(valeur, total) {
    if (!total || total <= 0) return 0;

    return Math.round((Number(valeur || 0) / total) * 100);
}

function hauteur(valeur, liste) {
    const maximum = Math.max(
        1,
        ...liste.map(item => Number(item.total || 0))
    );

    return Math.max(4, (Number(valeur || 0) / maximum) * 100);
}

function nomMois(mois) {
    if (!mois) return "";

    const [annee, numero] = mois.split("-");
    const date = new Date(Number(annee), Number(numero) - 1, 1);

    return date.toLocaleDateString("fr-FR", { month: "short" });
}

/* ---------- ANIMATION DES CHIFFRES ---------- */

let imageAnimation = null;

function animerIndicateurs() {
    if (imageAnimation) {
        cancelAnimationFrame(imageAnimation);
        imageAnimation = null;
    }

    const cibles = { ...indicateurs.value };

    const sansAnimation =
        window.matchMedia &&
        window.matchMedia("(prefers-reduced-motion: reduce)").matches;

    if (sansAnimation) {
        Object.assign(affiches, cibles);
        return;
    }

    const debut = performance.now();
    const duree = 900;

    const etape = (maintenant) => {
        const progression = Math.min(1, (maintenant - debut) / duree);
        const adoucie = 1 - Math.pow(1 - progression, 3);

        Object.keys(cibles).forEach((cle) => {
            affiches[cle] = Math.round(Number(cibles[cle] || 0) * adoucie);
        });

        if (progression < 1) {
            imageAnimation = requestAnimationFrame(etape);
        } else {
            imageAnimation = null;
        }
    };

    imageAnimation = requestAnimationFrame(etape);
}

/* ---------- CHARGER LES STATISTIQUES ---------- */

async function chargerStatistiques() {
    chargement.value = true;
    erreur.value = "";

    try {
        const response = await api.get("/auth/admin/statistiques");
        const donnees = response.data;

        Object.assign(indicateurs.value, donnees.indicateurs);

        repartitionSexe.value = donnees.repartition_sexe || [];
        inscriptionsParFormation.value = donnees.inscriptions_par_formation || [];
        inscriptionsParMois.value = donnees.inscriptions_par_mois || [];
        repartitionStatuts.value = donnees.repartition_statuts || [];

        dateActualisation.value = new Date().toLocaleString("fr-FR");

        animerIndicateurs();

    } catch (error) {
        console.error("Erreur statistiques :", error);

        if (error.response?.status === 401) {
            erreur.value = "Votre session a expiré. Veuillez vous reconnecter.";
        } else if (error.response?.status === 403) {
            erreur.value = "Vous n'avez pas l'autorisation d'accéder à ces statistiques.";
        } else {
            erreur.value =
                error.response?.data?.message ||
                "Impossible de charger les statistiques. Vérifiez votre connexion au serveur.";
        }
    } finally {
        chargement.value = false;
    }
}

/* ---------- EXPORTER EN PDF ---------- */

function exporterPDF() {
    window.print();
}

/* ---------- EXPORTER EN EXCEL ---------- */

function exporterExcel() {

    // FEUILLE 1 : INDICATEURS PRINCIPAUX
    const donneesIndicateurs = [
        ["STATISTIQUES DU CRE DIOUGOUP PEUHL"],
        ["Date du rapport", dateActualisation.value],
        [],
        ["INDICATEUR", "VALEUR"],
        ["Total apprenants", indicateurs.value.total_apprenants],
        ["Total inscriptions", indicateurs.value.total_inscriptions],
        ["Inscriptions validées", indicateurs.value.inscriptions_validees],
        ["Inscriptions en attente", indicateurs.value.inscriptions_en_attente],
        ["Apprenants en formation", indicateurs.value.apprenants_en_formation],
        ["Formations actives", indicateurs.value.total_formations],
        ["Documents délivrés", indicateurs.value.total_documents_delivres],
        ["Total utilisateurs", indicateurs.value.total_utilisateurs],
        ["Utilisateurs actifs", indicateurs.value.utilisateurs_actifs],
        ["Utilisateurs inactifs", indicateurs.value.utilisateurs_inactifs],
    ];

    // FEUILLE 2 : RÉPARTITION PAR SEXE
    const donneesSexe = [
        ["RÉPARTITION PAR SEXE"],
        ["SEXE", "TOTAL"],
        ...repartitionSexe.value.map(item => [
            item.sexe,
            Number(item.total || 0)
        ])
    ];

    // FEUILLE 3 : INSCRIPTIONS PAR FORMATION
    const donneesFormations = [
        ["INSCRIPTIONS PAR FORMATION"],
        ["FORMATION", "TOTAL INSCRIPTIONS"],
        ...inscriptionsParFormation.value.map(item => [
            item.formation,
            Number(item.total || 0)
        ])
    ];

    // FEUILLE 4 : INSCRIPTIONS PAR MOIS
    const donneesMois = [
        ["ÉVOLUTION DES INSCRIPTIONS"],
        ["MOIS", "TOTAL INSCRIPTIONS"],
        ...inscriptionsParMois.value.map(item => [
            item.mois,
            Number(item.total || 0)
        ])
    ];

    // FEUILLE 5 : STATUTS
    const donneesStatuts = [
        ["RÉPARTITION DES INSCRIPTIONS PAR STATUT"],
        ["STATUT", "TOTAL"],
        ...repartitionStatuts.value.map(item => [
            item.statut,
            Number(item.total || 0)
        ])
    ];

    // CRÉATION DU CLASSEUR
    const classeur = XLSX.utils.book_new();

    const feuilles = [
        { nom: "Indicateurs", donnees: donneesIndicateurs },
        { nom: "Répartition sexe", donnees: donneesSexe },
        { nom: "Formations", donnees: donneesFormations },
        { nom: "Inscriptions mensuelles", donnees: donneesMois },
        { nom: "Statuts", donnees: donneesStatuts }
    ];

    // AJOUT DES FEUILLES AU CLASSEUR
    feuilles.forEach(feuille => {
        const worksheet = XLSX.utils.aoa_to_sheet(feuille.donnees);

        worksheet["!cols"] = [
            { wch: 35 },
            { wch: 22 }
        ];

        XLSX.utils.book_append_sheet(
            classeur,
            worksheet,
            feuille.nom
        );
    });

    // TÉLÉCHARGEMENT
    XLSX.writeFile(
        classeur,
        "Statistiques_CRE_Diougoup_Peuhl.xlsx"
    );
}

onMounted(() => {
    chargerStatistiques();
});

onBeforeUnmount(() => {
    if (imageAnimation) {
        cancelAnimationFrame(imageAnimation);
    }
});
</script>

<style scoped>

/* =========================
   BASE
========================= */

.statistiques-page {
    --bleu: #3B5998;
    --vert: #2E7D32;
    --encre: #0f172a;
    --gris: #64748b;
    --bord: #e8edf4;

    width: 100%;
    min-width: 0;
    padding: 25px;
    box-sizing: border-box;
    color: var(--encre);
    font-family: "Inter", "Segoe UI", system-ui, -apple-system, Arial, sans-serif;
    container-type: inline-size;
}

.statistiques-page *,
.statistiques-page *::before,
.statistiques-page *::after {
    box-sizing: border-box;
}

.statistiques-page h1,
.statistiques-page h2,
.statistiques-page h3,
.statistiques-page h4,
.statistiques-page p {
    margin: 0;
}

@keyframes apparition {
    from {
        opacity: 0;
        transform: translateY(14px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* =========================
   BANDEAU D'EN-TÊTE
========================= */

.hero {
    position: relative;
    overflow: hidden;
    margin-bottom: 26px;
    padding: 30px 32px;
    border-radius: 26px;
    color: white;
    background: linear-gradient(120deg, #2b4480 0%, #3B5998 42%, #2E7D32 100%);
    box-shadow: 0 22px 40px -22px rgba(43, 68, 128, 0.7);
}

.hero-deco {
    position: absolute;
    border-radius: 50%;
    pointer-events: none;
}

.hero-deco-1 {
    top: -90px;
    right: -60px;
    width: 280px;
    height: 280px;
    background: radial-gradient(circle, rgba(255, 255, 255, 0.22), transparent 70%);
}

.hero-deco-2 {
    bottom: -120px;
    left: 28%;
    width: 320px;
    height: 320px;
    background: radial-gradient(circle, rgba(255, 255, 255, 0.12), transparent 70%);
}

.hero-haut {
    position: relative;
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 24px;
}

.hero-texte {
    min-width: 0;
    max-width: 640px;
}

.hero-etiquette {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 6px 14px;
    margin-bottom: 14px;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.16);
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.4px;
    text-transform: uppercase;
}

.hero h1 {
    font-size: 30px;
    font-weight: 800;
    letter-spacing: -0.5px;
}

.hero-texte p {
    margin-top: 10px;
    font-size: 14.5px;
    line-height: 1.65;
    color: rgba(255, 255, 255, 0.88);
}

.chip-date {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    margin-top: 16px;
    padding: 6px 13px;
    border-radius: 999px;
    background: rgba(0, 0, 0, 0.16);
    font-size: 12px;
    color: rgba(255, 255, 255, 0.92);
}

.header-actions {
    display: flex;
    flex-wrap: wrap;
    justify-content: flex-end;
    gap: 10px;
}

.btn-hero {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 9px;
    padding: 11px 18px;
    border: 1px solid rgba(255, 255, 255, 0.38);
    border-radius: 12px;
    background: rgba(255, 255, 255, 0.14);
    color: white;
    font-family: inherit;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    backdrop-filter: blur(6px);
    transition: transform 0.2s, background 0.2s;
}

.btn-hero:hover {
    background: rgba(255, 255, 255, 0.26);
    transform: translateY(-2px);
}

.btn-principal {
    background: white;
    color: var(--bleu);
    border-color: white;
}

.btn-principal:hover {
    background: #f1f5ff;
}

.btn-hero:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    transform: none;
}

/* Indicateurs clés dans le bandeau */

.hero-stats {
    position: relative;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 14px;
    margin-top: 26px;
}

.hero-stat {
    padding: 16px 18px;
    border: 1px solid rgba(255, 255, 255, 0.22);
    border-radius: 18px;
    background: rgba(255, 255, 255, 0.13);
    backdrop-filter: blur(6px);
    min-width: 0;
}

.hero-stat span {
    display: block;
    font-size: 12px;
    font-weight: 600;
    color: rgba(255, 255, 255, 0.82);
}

.hero-stat strong {
    display: block;
    margin: 6px 0 10px;
    font-size: 28px;
    font-weight: 800;
    letter-spacing: -0.5px;
    font-variant-numeric: tabular-nums;
}

.hero-stat small {
    display: block;
    margin-top: 9px;
    font-size: 11px;
    color: rgba(255, 255, 255, 0.72);
}

.mini-barre {
    height: 6px;
    border-radius: 999px;
    background: rgba(255, 255, 255, 0.22);
    overflow: hidden;
}

.mini-barre div {
    height: 100%;
    border-radius: 999px;
    background: white;
    animation: remplir 0.9s ease both;
}

@keyframes remplir {
    from {
        width: 0;
    }
}

/* =========================
   INDICATEURS
========================= */

.stats-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(215px, 1fr));
    gap: 18px;
    margin-bottom: 22px;
}

.stat-card {
    --accent: #3B5998;
    --accent-2: #6d8bd0;

    position: relative;
    display: flex;
    align-items: center;
    gap: 16px;
    min-width: 0;
    padding: 20px;
    overflow: hidden;
    border: 1px solid var(--bord);
    border-radius: 20px;
    background: white;
    box-shadow: 0 10px 30px -14px rgba(30, 58, 120, 0.22);
    transition: transform 0.25s, box-shadow 0.25s;
    animation: apparition 0.6s ease both;
    animation-delay: calc(var(--i, 0) * 60ms);
}

.stat-card::after {
    content: "";
    position: absolute;
    top: -30px;
    right: -30px;
    width: 100px;
    height: 100px;
    border-radius: 50%;
    background: var(--accent);
    opacity: 0.07;
}

.stat-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 18px 34px -14px rgba(30, 58, 120, 0.32);
}

.stat-card.blue   { --accent: #3B5998; --accent-2: #6d8bd0; }
.stat-card.green  { --accent: #2E7D32; --accent-2: #66bb6a; }
.stat-card.orange { --accent: #f59e0b; --accent-2: #fbbf24; }
.stat-card.purple { --accent: #7c4dff; --accent-2: #a78bfa; }
.stat-card.teal   { --accent: #0d9488; --accent-2: #2dd4bf; }
.stat-card.red    { --accent: #e11d48; --accent-2: #fb7185; }
.stat-card.dark   { --accent: #1e3a5f; --accent-2: #4f6d94; }
.stat-card.gray   { --accent: #64748b; --accent-2: #94a3b8; }

.stat-icon {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 54px;
    height: 54px;
    border-radius: 17px;
    background: linear-gradient(135deg, var(--accent), var(--accent-2));
    box-shadow: 0 10px 18px -8px var(--accent);
    color: white;
    font-size: 21px;
}

.stat-info {
    min-width: 0;
}

.stat-info span {
    display: block;
    color: var(--gris);
    font-size: 12.5px;
    font-weight: 600;
}

.stat-info h2 {
    margin: 4px 0 3px;
    color: var(--encre);
    font-size: 29px;
    font-weight: 800;
    letter-spacing: -0.5px;
    font-variant-numeric: tabular-nums;
}

.stat-info small {
    color: #94a3b8;
    font-size: 11.5px;
}

/* =========================
   GRAPHIQUES
========================= */

.charts-grid {
    display: grid;
    grid-template-columns: repeat(12, minmax(0, 1fr));
    gap: 20px;
}

.chart-card {
    min-width: 0;
    padding: 24px;
    border: 1px solid var(--bord);
    border-radius: 22px;
    background: white;
    box-shadow: 0 10px 30px -14px rgba(30, 58, 120, 0.2);
    animation: apparition 0.6s ease both;
    animation-delay: calc(var(--i, 0) * 60ms);
}

.col-8 { grid-column: span 8; }
.col-4 { grid-column: span 4; }
.col-5 { grid-column: span 5; }
.col-7 { grid-column: span 7; }

.section-title {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 24px;
}

.titre-icone {
    display: flex;
    align-items: center;
    gap: 13px;
    min-width: 0;
}

.icone-rond {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 42px;
    height: 42px;
    border-radius: 13px;
    font-size: 17px;
}

.icone-rond.blue   { background: #e8efff; color: #3B5998; }
.icone-rond.pink   { background: #ffe8f2; color: #ec6aa5; }
.icone-rond.orange { background: #fff3dc; color: #f59e0b; }
.icone-rond.green  { background: #e4f5e8; color: #2E7D32; }

.section-title h3 {
    color: var(--encre);
    font-size: 16px;
    font-weight: 800;
}

.section-title p {
    margin-top: 3px;
    color: #94a3b8;
    font-size: 12px;
}

.chips {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
}

.chip {
    padding: 6px 12px;
    border-radius: 999px;
    background: #eef2fb;
    color: var(--bleu);
    font-size: 12px;
    font-weight: 600;
}

.chip-vert {
    background: #e4f5e8;
    color: var(--vert);
}

/* =========================
   GRAPHIQUE EN BARRES
========================= */

.bar-chart {
    display: flex;
    align-items: flex-end;
    gap: 10px;
    padding-top: 28px;
}

.bar-item {
    display: flex;
    flex: 1;
    flex-direction: column;
    align-items: center;
    min-width: 0;
}

.bar-colonne {
    position: relative;
    display: flex;
    align-items: flex-end;
    justify-content: center;
    width: 100%;
    height: 180px;
    border-radius: 12px;
    background: repeating-linear-gradient(
        to top,
        #f8fafc 0,
        #f8fafc calc(25% - 1px),
        #edf1f7 calc(25% - 1px),
        #edf1f7 25%
    );
}

.bar-fill {
    position: relative;
    width: 62%;
    max-width: 46px;
    min-height: 6px;
    border-radius: 10px 10px 4px 4px;
    background: linear-gradient(180deg, #6d8bd0 0%, #3B5998 100%);
    box-shadow: 0 8px 16px -8px rgba(59, 89, 152, 0.7);
    transform-origin: bottom;
    animation: monter 0.9s cubic-bezier(0.2, 0.8, 0.2, 1) both;
    animation-delay: calc(var(--i, 0) * 60ms);
    transition: filter 0.2s;
}

.bar-item:hover .bar-fill {
    filter: brightness(1.12);
}

@keyframes monter {
    from {
        transform: scaleY(0);
    }
}

.bar-value {
    position: absolute;
    top: -24px;
    left: 50%;
    transform: translateX(-50%);
    color: #475569;
    font-size: 11.5px;
    font-weight: 800;
    font-variant-numeric: tabular-nums;
}

.bar-label {
    margin-top: 10px;
    color: var(--gris);
    font-size: 11.5px;
    font-weight: 600;
    text-transform: capitalize;
}

/* =========================
   ANNEAUX
========================= */

.donut-bloc {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 24px;
}

.donut {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 190px;
    max-width: 100%;
    aspect-ratio: 1;
    border-radius: 50%;
    box-shadow: 0 14px 26px -14px rgba(30, 58, 120, 0.5);
}

.donut-centre {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 64%;
    aspect-ratio: 1;
    border-radius: 50%;
    background: white;
}

.donut-centre strong {
    font-size: 28px;
    font-weight: 800;
    letter-spacing: -0.5px;
    font-variant-numeric: tabular-nums;
}

.donut-centre span {
    margin-top: 2px;
    color: #94a3b8;
    font-size: 11.5px;
}

.legende {
    display: flex;
    flex-direction: column;
    gap: 11px;
    width: 100%;
    margin: 0;
    padding: 0;
    list-style: none;
}

.legende li {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 10px 13px;
    border-radius: 13px;
    background: #f8fafc;
    font-size: 13px;
}

.legende-nom {
    flex: 1;
    min-width: 0;
    color: #475569;
    overflow-wrap: anywhere;
}

.legende strong {
    font-variant-numeric: tabular-nums;
}

.legende em {
    min-width: 44px;
    color: #94a3b8;
    font-size: 12px;
    font-style: normal;
    text-align: right;
}

.point {
    display: inline-block;
    flex-shrink: 0;
    width: 10px;
    height: 10px;
    border-radius: 50%;
}

.point.vert {
    background: #2E7D32;
}

.point.rouge {
    background: #ef4444;
}

/* =========================
   COMPTES UTILISATEURS
========================= */

.comptes {
    margin-top: 24px;
    padding-top: 20px;
    border-top: 1px dashed #dbe3ee;
}

.comptes-entete {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 12px;
}

.comptes-entete h4 {
    font-size: 13.5px;
    font-weight: 800;
}

.comptes-entete span {
    color: #94a3b8;
    font-size: 12px;
}

.comptes-barre {
    height: 9px;
    border-radius: 999px;
    background: #fee2e2;
    overflow: hidden;
}

.comptes-actifs {
    height: 100%;
    border-radius: 999px;
    background: linear-gradient(90deg, #2E7D32, #66bb6a);
    animation: remplir 0.9s ease both;
}

.comptes-legende {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 8px;
    margin-top: 12px;
    color: var(--gris);
    font-size: 12px;
}

.comptes-legende span {
    display: inline-flex;
    align-items: center;
    gap: 7px;
}

.comptes-legende strong {
    color: var(--encre);
}

/* =========================
   CLASSEMENT DES FORMATIONS
========================= */

.formation-list {
    display: flex;
    flex-direction: column;
    gap: 16px;
}

.formation-item {
    display: flex;
    align-items: center;
    gap: 14px;
}

.rang {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 34px;
    height: 34px;
    border-radius: 11px;
    background: #eef2f7;
    color: var(--gris);
    font-size: 13px;
    font-weight: 800;
}

.rang-1 {
    background: linear-gradient(135deg, #fbbf24, #f59e0b);
    color: white;
    box-shadow: 0 6px 12px -6px #f59e0b;
}

.rang-2 {
    background: linear-gradient(135deg, #cbd5e1, #94a3b8);
    color: white;
}

.rang-3 {
    background: linear-gradient(135deg, #e0a070, #c2763c);
    color: white;
}

.formation-corps {
    flex: 1;
    min-width: 0;
}

.formation-info {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 8px;
    font-size: 13px;
}

.formation-nom {
    min-width: 0;
    color: #334155;
    font-weight: 600;
    overflow-wrap: anywhere;
}

.formation-chiffres {
    display: inline-flex;
    align-items: baseline;
    gap: 8px;
    flex-shrink: 0;
}

.formation-chiffres strong {
    font-variant-numeric: tabular-nums;
}

.formation-chiffres em {
    color: #94a3b8;
    font-size: 11.5px;
    font-style: normal;
}

.progress-track {
    width: 100%;
    height: 9px;
    border-radius: 999px;
    background: #edf1f7;
    overflow: hidden;
}

.progress-fill {
    height: 100%;
    border-radius: 999px;
    animation: remplir 0.9s ease both;
}

.formation-fill {
    background: linear-gradient(90deg, #2E7D32, #66bb6a);
}

.btn-voir-plus {
    align-self: center;
    margin-top: 4px;
    padding: 10px 20px;
    border: none;
    border-radius: 12px;
    background: #eef2fb;
    color: var(--bleu);
    font-family: inherit;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    transition: background 0.2s, color 0.2s;
}

.btn-voir-plus:hover {
    background: var(--bleu);
    color: white;
}

/* =========================
   ÉTATS : VIDE, CHARGEMENT, ERREUR
========================= */

.empty-chart {
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 140px;
    border-radius: 16px;
    background: #f8fafc;
    color: #94a3b8;
    font-size: 13px;
    text-align: center;
    padding: 15px;
}

.squelette-grille {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(215px, 1fr));
    gap: 18px;
    margin-bottom: 22px;
}

.squelette-graphiques {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 20px;
}

.bloc-squelette {
    border-radius: 22px;
    background: linear-gradient(90deg, #eaeff6 25%, #f7f9fc 37%, #eaeff6 63%);
    background-size: 400% 100%;
    animation: brillance 1.4s ease infinite;
}

.carte-sq {
    height: 94px;
}

.grand-sq {
    height: 300px;
}

@keyframes brillance {
    0% {
        background-position: 100% 50%;
    }
    100% {
        background-position: 0 50%;
    }
}

.message-erreur {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 14px;
    padding: 40px 20px;
    border: 1px solid #fde2e2;
    border-radius: 22px;
    background: white;
    color: #b91c1c;
    text-align: center;
    box-shadow: 0 10px 30px -14px rgba(185, 28, 28, 0.25);
}

.erreur-icone {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 56px;
    height: 56px;
    border-radius: 50%;
    background: #fee2e2;
    font-size: 24px;
}

.message-erreur button {
    padding: 11px 22px;
    border: none;
    border-radius: 12px;
    background: var(--bleu);
    color: white;
    font-family: inherit;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
}

/* =========================
   ADAPTATION À LA LARGEUR DISPONIBLE
========================= */

@container (max-width: 900px) {

    .col-8,
    .col-4,
    .col-5,
    .col-7 {
        grid-column: span 12;
    }

    .hero-haut {
        flex-direction: column;
    }

    .header-actions {
        justify-content: flex-start;
    }

    .donut-bloc {
        flex-direction: row;
        flex-wrap: wrap;
        justify-content: center;
    }

    .legende {
        flex: 1;
        min-width: 230px;
    }
}

@container (max-width: 560px) {

    .hero {
        padding: 22px 18px;
        border-radius: 20px;
    }

    .hero h1 {
        font-size: 23px;
    }

    .header-actions {
        width: 100%;
    }

    .btn-hero {
        flex: 1;
    }

    .chart-card {
        padding: 18px;
    }

    .bar-chart {
        gap: 6px;
    }

    .bar-colonne {
        height: 150px;
    }
}

@media (max-width: 550px) {
    .statistiques-page {
        padding: 12px;
    }
}

@media (prefers-reduced-motion: reduce) {
    .statistiques-page * {
        animation: none !important;
        transition: none !important;
    }
}

/* =========================
   IMPRESSION / EXPORT PDF
========================= */

@media print {

    @page {
        size: A4 landscape;
        margin: 10mm;
    }

    .statistiques-page {
        padding: 0 !important;
    }

    .statistiques-page,
    .statistiques-page * {
        animation: none !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
    }

    .header-actions {
        display: none !important;
    }

    .hero {
        box-shadow: none !important;
        margin-bottom: 14px;
        padding: 20px 24px;
    }

    .stats-grid {
        grid-template-columns: repeat(4, 1fr) !important;
        gap: 10px !important;
    }

    .charts-grid {
        grid-template-columns: repeat(12, 1fr) !important;
        gap: 12px !important;
    }

    .col-8 { grid-column: span 8 !important; }
    .col-4 { grid-column: span 4 !important; }
    .col-5 { grid-column: span 5 !important; }
    .col-7 { grid-column: span 7 !important; }

    .stat-card,
    .chart-card {
        box-shadow: none !important;
        border: 1px solid #ddd !important;
        break-inside: avoid;
    }

    .btn-voir-plus {
        display: none !important;
    }
}

</style>
