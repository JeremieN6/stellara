<template>
  <section class="min-h-screen py-24">
    <div class="section-shell max-w-3xl">
      <h1 class="font-display text-3xl sm:text-4xl text-white mb-10">Conditions Générales de Vente</h1>

      <div class="glass-panel p-8 sm:p-10 space-y-8 text-slate-300 leading-7 text-sm">
        <div>
          <h2 class="font-display text-lg text-white mb-3">1. Objet</h2>
          <p>
            Les présentes conditions générales de vente (CGV) s'appliquent à tout achat effectué sur le
            site Stellara : le rapport "Carte Natale Intégrale" (paiement unique) et l'abonnement
            "Orbite Premium" (mensuel ou annuel). Elles complètent les
            <NuxtLink to="/mentions-legales" class="text-amber-400 hover:text-amber-300">mentions légales</NuxtLink>
            et la <NuxtLink to="/politique-de-confidentialite" class="text-amber-400 hover:text-amber-300">politique de confidentialité</NuxtLink>
            du site.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">2. Identification du vendeur</h2>
          <p>Stellara est édité et vendu par une personne physique.</p>
          <p class="mt-2 text-slate-400">
            <em>
              [À COMPLÉTER avant mise en ligne : numéro SIRET non encore communiqué ; adresse postale
              de l'éditeur non encore communiquée. La vente commerciale de contenus payants nécessite en
              principe une immatriculation (par exemple en auto-entrepreneur) — point à régler séparément
              de la rédaction de cette page.]
            </em>
          </p>
          <p class="mt-2">
            Contact : <a href="mailto:contact.stellara@sassify.fr" class="text-amber-400 hover:text-amber-300">contact.stellara@sassify.fr</a>
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">3. Produits et prix</h2>
          <ul class="list-disc pl-5 space-y-2">
            <li><strong class="text-white">Constellation Découverte</strong> : rapport essentiel, gratuit (0€).</li>
            <li><strong class="text-white">Carte Natale Intégrale</strong> : rapport complet, paiement unique de 9,99€ TTC.</li>
            <li><strong class="text-white">Orbite Premium</strong> : abonnement avec reconduction automatique, 19€ TTC par mois ou 149€ TTC par an.</li>
          </ul>
          <p class="mt-3">
            Les prix sont indiqués en euros, toutes taxes comprises. Stellara se réserve le droit de modifier
            ses prix à tout moment ; le prix applicable est celui affiché au moment de la commande.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">4. Paiement</h2>
          <p>
            Le paiement est réalisé intégralement via Stripe, prestataire de paiement sécurisé. Stellara ne
            reçoit ni ne conserve vos coordonnées bancaires. Le compte est débité au moment de la commande
            pour le paiement unique, et selon la périodicité choisie (mensuelle ou annuelle) pour l'abonnement.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">5. Livraison du contenu numérique</h2>
          <p>
            Tous les produits vendus sur Stellara sont des contenus numériques fournis par voie électronique
            et non sur un support matériel. Le rapport "Carte Natale Intégrale" est généré et mis à votre
            disposition immédiatement après confirmation du paiement. L'accès aux fonctionnalités "Orbite
            Premium" est activé immédiatement après confirmation du paiement et reste disponible pendant
            toute la durée de validité de l'abonnement.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">6. Droit de rétractation</h2>
          <p>
            Conformément à l'article L221-28 du Code de la consommation, le droit de rétractation ne peut
            pas être exercé pour la fourniture d'un contenu numérique non fourni sur un support matériel
            dont l'exécution a commencé après accord préalable exprès du consommateur et renoncement
            exprès à son droit de rétractation.
          </p>
          <p class="mt-2">
            Avant toute confirmation de paiement, Stellara recueille cet accord exprès et cette renonciation
            au moyen d'une case à cocher dédiée, distincte de l'acceptation des présentes CGV. En cochant
            cette case, vous demandez l'exécution immédiate du service et renoncez expressément à votre droit
            de rétractation de 14 jours pour l'achat concerné.
          </p>
          <p class="mt-2 text-slate-400">
            <em>
              [Point signalé séparément à l'éditeur avant rédaction : cette case n'existait pas encore dans
              le code du tunnel de paiement au moment de la rédaction de cette page ; son ajout a été validé
              et doit être vérifié en ligne avant toute mise en production de cette page.]
            </em>
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">7. Résiliation de l'abonnement Orbite Premium</h2>
          <p>
            L'abonnement est reconduit automatiquement à chaque échéance (mensuelle ou annuelle selon la
            formule choisie), jusqu'à sa résiliation. Vous pouvez résilier à tout moment en écrivant à
            <a href="mailto:contact.stellara@sassify.fr" class="text-amber-400 hover:text-amber-300">contact.stellara@sassify.fr</a>.
            La résiliation prend effet à la fin de la période de facturation en cours : vous continuez à
            bénéficier de l'abonnement jusqu'à cette échéance, sans reconduction ultérieure, et aucun
            remboursement au prorata n'est effectué pour la période déjà entamée.
          </p>
          <p class="mt-2 text-slate-400">
            <em>
              [À valider : un espace self-service de résiliation directement depuis votre compte est
              envisagé mais n'existe pas encore ; la résiliation se fait aujourd'hui exclusivement par email.]
            </em>
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">8. Absence de remboursement du paiement unique</h2>
          <p>
            Le rapport "Carte Natale Intégrale" étant un contenu numérique livré immédiatement avec votre
            accord exprès et votre renonciation au droit de rétractation (voir article 6), aucun
            remboursement n'est possible une fois le rapport généré, sauf anomalie technique avérée
            empêchant la génération ou la consultation du rapport, à signaler à l'adresse de contact ci-dessus.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">9. Programme d'affiliation</h2>
          <p>
            Stellara propose un programme d'affiliation permettant à des partenaires de recommander le
            service en échange d'une commission sur les ventes réalisées via leur lien personnel. Ce
            programme ne modifie ni le prix ni les conditions de vente applicables au client final.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">10. Nature du service</h2>
          <p>
            Les thèmes natals et analyses astrologiques fournis par Stellara sont proposés à titre
            divertissant et indicatif uniquement. Ils ne constituent pas un conseil professionnel
            (médical, juridique, financier ou autre) de quelque nature que ce soit.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">11. Médiation de la consommation</h2>
          <p class="text-slate-400">
            <em>
              [À COMPLÉTER avant mise en ligne : conformément à l'article L616-1 du Code de la consommation,
              un médiateur de la consommation accrédité doit être nommé ici avec ses coordonnées complètes
              (nom, adresse postale, site web). Aucun médiateur n'a encore été désigné à ce jour.]
            </em>
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">12. Droit applicable</h2>
          <p>
            Les présentes CGV sont soumises au droit français. En cas de litige, et après tentative de
            résolution amiable (notamment via le médiateur mentionné à l'article 11), les tribunaux
            français compétents seront seuls saisis.
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
useSeoMeta({
  title: 'Conditions Générales de Vente — Stellara',
  robots: 'noindex',
})
</script>
